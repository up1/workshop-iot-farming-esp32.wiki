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
void setup() {
  pinMode(4, OUTPUT);
  pinMode(5, OUTPUT);
}

void loop() {
  // เปิด LED
  digitalWrite(4, HIGH);  
  digitalWrite(5, HIGH);
  delay(5000);            // รอ 5 วินาที

  // ปิด LED
  digitalWrite(4, LOW);  
  digitalWrite(5, LOW);   
  delay(1000);            // รอ 1 วินาที
}
```


## Example 2 :: Make JSON, Connect WiFi, Send data to API