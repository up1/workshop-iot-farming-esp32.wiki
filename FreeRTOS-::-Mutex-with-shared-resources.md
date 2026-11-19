# FreeRTOS :: Mutex with shared resources


## Code example
* runs two tasks on separate CPU cores that safely increment a shared counter and print to the Serial monitor without overlapping

```
// 1. Declare the mutex handle and a shared resource
SemaphoreHandle_t xMutex;
int sharedCounter = 0;

void TaskIncrement(void *pvParameters) {
  const char *taskName = (const char *)pvParameters;

  while (1) {
    // 2. Attempt to take the mutex (wait indefinitely until available)
    if (xSemaphoreTake(xMutex, portMAX_DELAY) == pdTRUE) {
      
      // --- Critical Section Start ---
      sharedCounter++;
      Serial.print(taskName);
      Serial.print(" updated counter to: ");
      Serial.println(sharedCounter);
      // --- Critical Section End ---

      // 3. Release the mutex so other tasks can use the resource
      xSemaphoreGive(xMutex);
    }

    // Yield briefly so the other task gets a chance to acquire the mutex
    vTaskDelay(pdMS_TO_TICKS(500));
  }
}

void setup() {
  Serial.begin(115200);

  // 4. Create the mutex before starting tasks
  xMutex = xSemaphoreCreateMutex();

  if (xMutex != NULL) {
    // Create two tasks pinned to different cores
    xTaskCreatePinnedToCore(TaskIncrement, "Task 1", 2048, (void *)"Task 1", 1, NULL, 0);
    xTaskCreatePinnedToCore(TaskIncrement, "Task 2", 2048, (void *)"Task 2", 1, NULL, 1);
  }
}

void loop() {
  // Empty: FreeRTOS scheduler manages the tasks
}
```

## Key Rules
* Same-task ownership. The task that calls `xSemaphoreTake()` must be the exact same task that calls `xSemaphoreGive()`
* No interrupts. Never call mutex functions inside an Interrupt Service Routine (ISR). Mutexes rely on priority inheritance, which requires a task context
* Include a delay or yield. If a task releases a mutex inside a tight while(1) loop without a vTaskDelay(), it will often re-acquire the mutex immediately before a waiting task on the same core gets a time slice