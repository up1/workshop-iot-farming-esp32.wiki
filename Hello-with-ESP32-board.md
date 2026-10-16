# Hello with ESP32 board
* Tools -> Board -> ESP32 Dev Module
* Tools -> Ports. -> `xxxusb serial port`

## Write first program
```
void setup() {
  pinMode(2, OUTPUT);  // กำหนด GPIO 2 เป็น OUTPUT
}

void loop() {
  digitalWrite(2, HIGH);  // เปิด LED
  delay(2000);            // รอ 2 วินาที
  digitalWrite(2, LOW);   // ปิด LED
  delay(1000);            // รอ 1 วินาที
}
```
