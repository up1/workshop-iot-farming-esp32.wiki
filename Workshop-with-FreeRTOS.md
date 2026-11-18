# Workshop with FreeRTOS

## What is FreeRTOS ?
* FreeRTOS is a real-time operating system, designed to run on microcontrollers. 
* Allowing you to run multiple independent tasks concurrently across its dual processor cores without blocking code execution.
* ESP32 board core automatically compiles FreeRTOS in the background, meaning you do not need to install any extra libraries.

## Common Use Cases
* Separating Wi-Fi and sensor logic
* Real-time audio and signal processing
* Responsive user interfaces
* Safe inter-task data sharing

## Example 1 :: Blink 2 LEDs (ให้กระพริบต่างกัน)

### Demo code with sequential processing
```
const int led1Pin = 4;
const int led2Pin = 5;

const unsigned long timeIntervalLed1 = 5000;
const unsigned long timeIntervalLed2 = 1000;

void setup() {
  pinMode(led1Pin, OUTPUT);
  pinMode(led2Pin, OUTPUT);
}


long previousTimeLed1 = millis();
long previousTimeLed2 = millis();

void loop() {
  unsigned long currentTime = millis();

  int currentledState1 = (digitalRead(led1Pin) == HIGH) ? 0 : 1;
  int currentledState2 = (digitalRead(led2Pin) == HIGH) ? 0 : 1;

  // Led 1
  if(currentTime - previousTimeLed1 > timeIntervalLed1) {
    previousTimeLed1 = currentTime;
    digitalWrite(led1Pin, currentledState1);
  }


  // Led 2
  if(currentTime - previousTimeLed2 > timeIntervalLed2) {
    previousTimeLed2 = currentTime;
    digitalWrite(led2Pin, currentledState2);
  }
}
```

### Demo code with FreeRTOS
```
const int led1Pin = 4;
const int led2Pin = 5;

// Delay in milliseconds
const int delayLed1 = 5000;
const int delayLed2 = 1000;

// Task 1: toggle LED 1 every 5 seconds
void taskLed1(void *pvParameters) {
  while (true) {
    digitalWrite(led1Pin, !digitalRead(led1Pin));
    Serial.printf("Led1 task running on core %d\n", xPortGetCoreID());
    vTaskDelay(delayLed1 / portTICK_PERIOD_MS);
  }
}

// Task 2: toggle LED 2 every 1 second
void taskLed2(void *pvParameters) {
  while (true) {
    digitalWrite(led2Pin, !digitalRead(led2Pin));
    Serial.printf("Led2 task running on core %d\n", xPortGetCoreID());
    vTaskDelay(delayLed2 / portTICK_PERIOD_MS);
  }
}

void setup() {
  Serial.begin(115200);

  pinMode(led1Pin, OUTPUT);
  pinMode(led2Pin, OUTPUT);

  // xTaskCreate(function, name, stack size, parameter, priority, handle)
  xTaskCreate(taskLed1, "Led1", 2048, NULL, 1, NULL);
  xTaskCreate(taskLed2, "Led2", 2048, NULL, 1, NULL);
}

void loop() {
  // Nothing here, the tasks do all the work
  Serial.printf("Main loop running on core %d\n", xPortGetCoreID());
  delay(1000);
}
```


## Example 2 :: Make JSON, Connect WiFi, Send data to API