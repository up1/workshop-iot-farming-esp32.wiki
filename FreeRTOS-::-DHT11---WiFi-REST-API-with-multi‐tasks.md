# Detail
Separating your DHT11 sensor readings and Wi-Fi REST API uploads into two dedicated FreeRTOS tasks prevents slow HTTP requests from blocking sensor polling
* SensorTask
* NetworkTask

## Key Architectural Choices
* Passing a struct via Queue. Instead of managing two separate queues for temperature and humidity, bundling both floats into SensorData guarantees they stay synchronized when dequeued.
* 8192-byte stack on Core 0. HTTPClient and string concatenation consume significant memory; allocating 8192 bytes prevents Guru Meditation Error stack overflows during network requests.
* Built-in buffering. Because sensorQueue holds up to 10 readings, temporary Wi-Fi drops will not lose sensor data unless the outage lasts longer than 30 seconds (10 readings × 3 seconds).


## Example Code
```
#include <WiFi.h>
#include <HTTPClient.h>
#include <DHT.h>

// --- Hardware & Network Configuration ---
#define DHTPIN 4          // GPIO pin connected to DHT11 Data
#define DHTTYPE DHT11     // DHT11 sensor type

const char* ssid = "YOUR_WIFI_SSID";
const char* password = "YOUR_WIFI_PASSWORD";
const char* serverUrl = "http://your-api-domain.com";

// --- FreeRTOS & Sensor Objects ---
DHT dht(DHTPIN, DHTTYPE);
QueueHandle_t sensorQueue;

// Data structure to pass both readings together in one queue item
struct SensorData {
  float temperature;
  float humidity;
};

// --- Task 1: Read DHT11 Sensor (Pinned to Core 1) ---
void SensorTask(void *pvParameters) {
  dht.begin();
  SensorData data;

  for (;;) {
    // DHT11 requires at least 2 seconds between readings
    vTaskDelay(pdMS_TO_TICKS(3000));

    float h = dht.readHumidity();
    float t = dht.readTemperature(); // Celsius

    // Check if any reads failed and skip sending bad data
    if (isnan(h) || isnan(t)) {
      Serial.println("[Core 1] Failed to read from DHT11 sensor!");
      continue;
    }

    data.temperature = t;
    data.humidity = h;

    // Send struct to queue (overwrites oldest if queue is full, or waits 100ms)
    if (xQueueSend(sensorQueue, &data, pdMS_TO_TICKS(100)) == pdPASS) {
      Serial.printf("[Core 1] Queued -> Temp: %.1f°C, Humidity: %.1f%%\n", t, h);
    } else {
      Serial.println("[Core 1] Queue full! Network task is lagging.");
    }
  }
}

// --- Task 2: Wi-Fi & REST API POST (Pinned to Core 0) ---
void NetworkTask(void *pvParameters) {
  SensorData receivedData;

  for (;;) {
    // Ensure Wi-Fi stays connected before waiting for data
    if (WiFi.status() != WL_CONNECTED) {
      Serial.print("[Core 0] Connecting to Wi-Fi");
      WiFi.begin(ssid, password);
      while (WiFi.status() != WL_CONNECTED) {
        vTaskDelay(pdMS_TO_TICKS(500));
        Serial.print(".");
      }
      Serial.println("\n[Core 0] Wi-Fi Connected!");
    }

    // Wait indefinitely until SensorTask puts new data in the queue
    if (xQueueReceive(sensorQueue, &receivedData, portMAX_DELAY) == pdTRUE) {
      if (WiFi.status() == WL_CONNECTED) {
        HTTPClient http;
        http.begin(serverUrl);
        http.addHeader("Content-Type", "application/json");

        // Build JSON payload
        String jsonPayload = "{\"temperature\":" + String(receivedData.temperature, 1) +
                             ",\"humidity\":" + String(receivedData.humidity, 1) + "}";

        Serial.println("[Core 0] Sending POST: " + jsonPayload);
        int httpResponseCode = http.POST(jsonPayload);

        if (httpResponseCode > 0) {
          Serial.printf("[Core 0] HTTP Response code: %d\n", httpResponseCode);
        } else {
          Serial.printf("[Core 0] POST failed, error: %s\n", http.errorToString(httpResponseCode).c_str());
        }
        http.end();
      }
    }
  }
}

void setup() {
  Serial.begin(115200);
  WiFi.mode(WIFI_STA);

  // Create a queue capable of holding 10 SensorData structs
  sensorQueue = xQueueCreate(10, sizeof(SensorData));

  if (sensorQueue != NULL) {
    // SensorTask needs ~3072 bytes of stack; pinned to Core 1
    xTaskCreatePinnedToCore(SensorTask, "DHT11_Read", 3072, NULL, 2, NULL, 1);

    // NetworkTask needs larger stack (8192 bytes) for Wi-Fi & HTTPClient; pinned to Core 0
    xTaskCreatePinnedToCore(NetworkTask, "REST_API_Post", 8192, NULL, 1, NULL, 0);
  }
}

void loop() {
  // Delete the default Arduino loop task to save RAM
  vTaskDelete(NULL);
}
```