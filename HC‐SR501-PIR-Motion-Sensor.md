# HC-SR501 PIR Motion Sensor
* ตรวจจับความเคลื่อนไหวอินฟราเรด

## การต่อสายไฟ (Wiring)

ขาของ HC-SR501 | ขาของ ESP32 | หมายเหตุ
-- | -- | --
VCC | 5V (หรือ VIN) | โมดูลนี้ต้องการไฟเลี้ยง 4.5V–20V จึงควรต่อเข้าขา 5V ของบอร์ด
OUT | GPIO 13 (หรือขา Digital อื่นๆ) | สัญญาณขาออกเป็น 3.3V TTL ต่อเข้าขา GPIO ของ ESP32 ได้เลยโดยไม่ต้องแปลงแรงดัน
GND | GND | ต่อกราวด์ร่วมกัน

## Code
```
const int pirPin = 13;  // ขา GPIO ที่ต่อกับขา OUT ของเซนเซอร์
int pirState = LOW;     // เก็บสถานะล่าสุด

void setup() {
  Serial.begin(115200);
  pinMode(pirPin, INPUT);
  Serial.println("กำลังวอร์มเซนเซอร์ PIR (รอประมาณ 30-60 วินาที)...");
}

void loop() {
  int val = digitalRead(pirPin); // อ่านค่าสัญญาณจากเซนเซอร์

  if (val == HIGH) {
    if (pirState == LOW) {
      Serial.println("ตรวจพบการเคลื่อนไหว! (Motion Detected)");
      pirState = HIGH;
    }
  } else {
    if (pirState == HIGH) {
      Serial.println("หยุดเคลื่อนไหว (Motion Ended)");
      pirState = LOW;
    }
  }
  delay(100);
}
```

