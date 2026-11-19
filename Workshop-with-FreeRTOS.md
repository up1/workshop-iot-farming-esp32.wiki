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
Example code to print Core CPU of Task
```
Serial.begin(115200);
...
Serial.printf("Led1 task running on core %d\n", xPortGetCoreID());
```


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

### Demo code with pause and resume tasks
* Button on pin D22
```
const int led1Pin = 4;
const int led2Pin = 5;
const int buttonPin = 22;  // D22, button to GND (internal pull-up)

TaskHandle_t led1Handle = NULL;
TaskHandle_t led2Handle = NULL;
bool tasksPaused = false;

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

// Pause tasks while the button is pressed, resume when released
void pauseTasks() {
  vTaskSuspend(led1Handle);
  vTaskSuspend(led2Handle);
  Serial.println("Tasks paused");
}

void resumeTasks() {
  vTaskResume(led1Handle);
  vTaskResume(led2Handle);
  Serial.println("Tasks resumed");
}

void setup() {
  Serial.begin(115200);

  pinMode(led1Pin, OUTPUT);
  pinMode(led2Pin, OUTPUT);
  pinMode(buttonPin, INPUT_PULLUP);  // idle = HIGH, pressed = LOW

  // xTaskCreate(function, name, stack size, parameter, priority, handle)
  xTaskCreate(taskLed1, "Led1", 2048, NULL, 1, &led1Handle);
  xTaskCreate(taskLed2, "Led2", 2048, NULL, 1, &led2Handle);
}

void loop() {
  bool pressed = (digitalRead(buttonPin) == LOW);

  if (pressed && !tasksPaused) {
    pauseTasks();
    tasksPaused = true;
  } else if (!pressed && tasksPaused) {
    resumeTasks();
    tasksPaused = false;
  }

  delay(100);  // poll + simple debounce
}
```