# HC-SR501 PIR Motion Sensor (PIR Sensor HC-SR501)
* ตรวจจับความเคลื่อนไหวอินฟราเรด

## การต่อสายไฟ (Wiring)

ขาของ HC-SR501 | ขาของ ESP32 | หมายเหตุ
-- | -- | --
VCC | 5V (หรือ VIN) | โมดูลนี้ต้องการไฟเลี้ยง 4.5V–20V จึงควรต่อเข้าขา 5V ของบอร์ด
OUT | GPIO 13 (หรือขา Digital อื่นๆ) | สัญญาณขาออกเป็น 3.3V TTL ต่อเข้าขา GPIO ของ ESP32 ได้เลยโดยไม่ต้องแปลงแรงดัน
GND | GND | ต่อกราวด์ร่วมกัน

## Code
* GPIO/D 23
```
const int pirPin = 23;  // ขา GPIO ที่ต่อกับขา OUT ของเซนเซอร์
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

## ข้อควรรู้และการปรับตั้งค่าบนตัวโมดูล
* ระยะเวลาวอร์มเครื่อง: หลังจากจ่ายไฟเข้าวงจร ควรรอประมาณ 30–60 วินาที เพื่อให้เซนเซอร์ปรับสภาพให้เสถียรก่อนเริ่มตรวจจับจริง
* ปุ่มปรับระยะตรวจจับ (Sensitivity): ตัวหมุนที่อยู่ใกล้ขอบบอร์ดด้านนอก ใช้ปรับระยะทางตรวจจับได้ตั้งแต่ประมาณ 3 ถึง 7 เมตร (หมุนตามเข็มนาฬิกาเพื่อเพิ่มระยะ)
* ปุ่มปรับเวลาหน่วง (Time Delay): ตัวหมุนอีกตัว ใช้ตั้งเวลาให้สัญญาณ HIGH ค้างไว้นานแค่ไหนหลังจากตรวจจับได้ ปรับได้ตั้งแต่ประมาณ 5 วินาที ถึง 5 นาที (หมุนทวนเข็มนาฬิกาจนสุดเพื่อตั้งเวลาให้สั้นที่สุดสำหรับทดสอบระบบ)

## ทำการเปิดหลอดไฟ เมื่อตรวจพบการเคลื่อนไหว
* D4 => GPIO 4 => LED OUTPUT

```
const int pirPin = 23;  // GPIO pin connected to PIR OUT
const int ledPin = 4;   // GPIO pin connected to LED (GPIO 4)
int pirState = LOW;     // Current motion state

void setup() {
  Serial.begin(115200);
  pinMode(pirPin, INPUT);
  pinMode(ledPin, OUTPUT);
  digitalWrite(ledPin, LOW); // Ensure LED starts off
  
  Serial.println("Warming up PIR sensor (30-60 seconds)...");
}

void loop() {
  int val = digitalRead(pirPin); // Read signal from PIR sensor

  if (val == HIGH) {
    digitalWrite(ledPin, HIGH); // Turn LED ON
    
    if (pirState == LOW) {
      Serial.println("Motion Detected! LED ON");
      pirState = HIGH;
    }
  } else {
    digitalWrite(ledPin, LOW); // Turn LED OFF
    
    if (pirState == HIGH) {
      Serial.println("Motion Ended. LED OFF");
      pirState = LOW;
    }
  }
  delay(100);
}
```

