# Digital Read and Digital Write from GPIO(General Purpose Input/Output)
* Digital Read (Input) ใช้สำหรับอ่านสถานะของ pin GPIO ที่เชื่อมต่อกับอุปกรณ์
  * ปุ่มกด
  * เซ็นเซอร์แบบดิจิทัล
* Digital Write (Output) ใช้สำหรับควบคุมอุปกรณ์ (LOW=0 , HIGH=1)
  * หลอดไฟ LED
  * Relay

## GPIO
* Digital Input/Output: สำหรับการอ่านและเขียนค่าดิจิทัล (0 หรือ 1)
* Analog Input: สำหรับการอ่านค่าจากเซ็นเซอร์แบบ analog
* PWM Output: สำหรับการสร้างสัญญาณ PWM(Pulse Width Modulation) เช่น ควบคุมความสว่างของ LED
  * a technique used to simulate analog behavior using digital signals

## Code 
```
const int buttonPin = 4;  // GPIO 4 connected to push button
const int ledPin = 5;     // GPIO 5 connected to LED

void setup() {
  Serial.begin(115200);
  // Use INPUT_PULLUP or an external pull-down resistor for stable readings
  pinMode(buttonPin, INPUT_PULLUP); 
  pinMode(ledPin, OUTPUT);
}

void loop() {
  // Read the button state (LOW when pressed if using INPUT_PULLUP)
  int val = digitalRead(buttonPin); 
  // ดูค่าใน Serial Monitor (ยังไม่กด = 1, กด = 0)
  Serial.println(val);
  
  if (val == LOW) {
    digitalWrite(ledPin, HIGH); // Turn LED on
  } else {
    digitalWrite(ledPin, LOW);  // Turn LED off
  }
  delay(100); // หน่วงเวลาเล็กน้อยให้อ่านค่าใน Serial Monitor ง่ายขึ้น
}

```