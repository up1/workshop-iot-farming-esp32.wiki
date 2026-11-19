# FreeRTOS :: Show status of tasks

## List of task's status

State (eTaskState) | vTaskList() Char | ESP32 Behavior
-- | -- | --
eRunning | X | Actively executing on Core 0 or Core 1 (up to 2 tasks at once on dual-core chips).
eReady | R | Ready to run, waiting in the ready queue for a core to become free.
eBlocked | B | Waiting on vTaskDelay(), a queue, semaphore, mutex, or Wi-Fi/BLE event.
eSuspended | S | Paused via vTaskSuspend().
eDeleted | D | Deleted via vTaskDelete(), waiting for the IDLE0 or IDLE1 task to clean up its memory.


## Code example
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

TaskHandle_t led1Handle = NULL;
TaskHandle_t led2Handle = NULL;

const char *stateName(eTaskState s) {
  switch (s) {
    case eRunning:   return "Running";
    case eReady:     return "Ready";
    case eBlocked:   return "Blocked";
    case eSuspended: return "Suspended";
    case eDeleted:   return "Deleted";
    default:         return "Unknown";
  }
}

void printTaskStatus(TaskHandle_t h) {
  if (h == NULL) return;
  Serial.printf("  %-6s state=%-9s priority=%u stack_free=%u bytes\n",
                pcTaskGetName(h),
                stateName(eTaskGetState(h)),
                (unsigned)uxTaskPriorityGet(h),
                (unsigned)uxTaskGetStackHighWaterMark(h));
}

void setup() {
  Serial.begin(115200);

  pinMode(led1Pin, OUTPUT);
  pinMode(led2Pin, OUTPUT);

  // xTaskCreate(function, name, stack size, parameter, priority, handle)
  xTaskCreate(taskLed1, "Led1", 2048, NULL, 1, &led1Handle);
  xTaskCreate(taskLed2, "Led2", 2048, NULL, 1, &led2Handle);
}

void loop() {
  // Tasks do the LED work; loop reports their status
  Serial.printf("Main loop running on core %d\n", xPortGetCoreID());
  Serial.println("Task status:");
  printTaskStatus(led1Handle);
  printTaskStatus(led2Handle);
  printTaskStatus(xTaskGetCurrentTaskHandle());  // loopTask itself
  delay(1000);
}
```