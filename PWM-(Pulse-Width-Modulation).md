# PWM (Pulse Width Modulation)
* เทคนิคการสร้างสัญญาณดิจิทัล (เปิด-ปิด 0 กับ 1) สลับกันด้วยความเร็วสูง เพื่อจำลองให้เกิดแรงดันไฟฟ้าแบบแอนะล็อก (Analog)

## หลักการทำงาน
```
บอร์ดอย่าง ESP32 สามารถจ่ายไฟออกขา GPIO ได้แค่ 2 ค่า คือ 0V (ปิด) และ 3.3V (เปิด) ไม่สามารถจ่ายไฟ 1.5V ออกมาตรงๆ ได้ 
จึงใช้ PWM เข้ามาช่วยโดยการ เปิดและปิดไฟสลับกันเร็วมาก จนตาคนมองไม่เห็นการกะพริบ แต่จะเห็นเป็นความสว่างที่เปลี่ยนไปแทน
```

## Brightness Level

Brightness Level | PWM Value (0–255) | Duty Cycle (%) | Effect
-- | -- | -- | --
Off | 0 | 0% | Completely off
Dim | 30 – 64 | ~12% – 25% | Faint glow
Medium | 128 | 50% | Half power
Bright | 200 | ~78% | High brightness
Full | 255 | 100% | Maximum brightness



## ค่าสำคัญ 2 อย่างใน PWM
1. Duty Cycle (รอบการทำงาน): คือสัดส่วนเวลาที่ "เปิดไฟ (ON)" เทียบกับเวลาทั้งหมดใน 1 รอบ มีหน่วยเป็นเปอร์เซ็นต์ (%)
   * Duty Cycle 0% = ปิดตลอดเวลา (ไฟดับ)
   * Duty Cycle 25% = เปิด 25% ปิด 75% (ไฟสว่างน้อย)
   * Duty Cycle 50% = เปิดครึ่ง ปิดครึ่ง (ไฟสว่างปานกลาง)
   * Duty Cycle 100% = เปิดตลอดเวลา (ไฟสว่างสุด)
2. Frequency (ความถี่): คือจำนวนครั้งที่สัญญาณเปิด-ปิดใน 1 วินาที (หน่วยเป็น Hz) ยิ่งความถี่สูง ไฟยิ่งนิ่งไม่กะพริบ 
   * สำหรับ LED นิยมใช้ประมาณ 1,000 Hz – 5,000 Hz

## Use cases
* หรี่ไฟ LED: ปรับความสว่างได้ตามต้องการ
* ควบคุมความเร็วมอเตอร์: ยิ่ง Duty Cycle สูง มอเตอร์ยิ่งหมุนเร็ว
* ควบคุมเซอร์โวมอเตอร์ (Servo): ใช้ความกว้างของสัญญาณ (Pulse) สั่งให้หมุนไปยังองศาต่างๆ

## Example code with analogWrite()
```
const int ledPin = 4; 

void setup() {
  pinMode(ledPin, OUTPUT);
}

void loop() {
  // 1. ปรับความสว่างแบบ Dim (สว่างน้อย ~15%)
  analogWrite(ledPin, 40);
  delay(1500);

  // 2. ปรับความสว่างปานกลาง (50%)
  analogWrite(ledPin, 128);
  delay(1500);

  // 3. ปรับความสว่างสูงสุด (100%)
  analogWrite(ledPin, 255);
  delay(1500);
}
```

## Example 2 :: with Fade
```
const int ledPin = 4;

void setup() {
  pinMode(ledPin, OUTPUT);
}

void loop() {
  // ค่อยๆ สว่างขึ้น (0 -> 255)
  for (int brightness = 0; brightness <= 255; brightness++) {
    analogWrite(ledPin, brightness);
    delay(10); // หน่วงเวลา 10ms ต่อ 1 ระดับ
  }

  // ค่อยๆ หรี่ลงจนดับ (255 -> 0)
  for (int brightness = 255; brightness >= 0; brightness--) {
    analogWrite(ledPin, brightness);
    delay(10);
  }
}
```

## Example 3 :: Smooth brightness with analogWriteResolution()
* Because human eyes notice small changes in dim light much more than in bright light, pairing 12-bit resolution with a simple gamma curve (pow()) makes the fade look completely linear to the human eye
```
const int ledPin = 4;
const int maxSteps = 255; // Virtual steps for smooth loop

void setup() {
  pinMode(ledPin, OUTPUT);
  analogWriteResolution(ledPin, 12); // 12-bit hardware output (0-4095)
}

void loop() {
  // Fade in with gamma correction
  for (int i = 0; i <= maxSteps; i++) {
    int pwmValue = pow((float)i / maxSteps, 2.2) * 4095;
    analogWrite(ledPin, pwmValue);
    delay(8);
  }

  // Fade out with gamma correction
  for (int i = maxSteps; i >= 0; i--) {
    int pwmValue = pow((float)i / maxSteps, 2.2) * 4095;
    analogWrite(ledPin, pwmValue);
    delay(8);
  }
}
```


