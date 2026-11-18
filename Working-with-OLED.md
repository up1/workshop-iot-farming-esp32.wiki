# OLED 0.96 นิ้ว (128x64 พิกเซล) แบบ 4 ขา (I2C) 
* Organic Light-Emitting Diode


## Specification

ขาของจอ OLED | ขาของบอร์ด ESP32 | หน้าที่ของขา
-- | -- | --
GND | GND | กราวด์ (ขั้วลบ)
VDD | 3V3 (3.3V) | ไฟเลี้ยงบอร์ด (ใช้ 3.3V จะปลอดภัยต่อชิป ESP32 ที่สุด)
SCK (หรือ SCL) | GPIO 22 (D22) | สัญญาณนาฬิกา (I2C Clock)
SDA | GPIO 21 (D21) | สัญญาณข้อมูล (I2C Data)

## การต่อสาย

ตำแหน่งรูแถวของจอ OLED | ตำแหน่งรูแถวของ ESP32 | ข้อควรระวัง
-- | -- | --
GND | GND | ใช้สายสีดำหรือสีน้ำเงินเพื่อง่ายต่อการไล่วงจร
VDD | 3V3 | ใช้ไฟ 3.3V เท่านั้น เพื่อป้องกันความเสียหายต่อขา I2C
SCK | D22 (GPIO 22) | สัญญาณนาฬิกา (บางบอร์ดเขียนว่า G22 หรือ P22)
SDA | D21 (GPIO 21) | สัญญาณข้อมูล (บางบอร์ดเขียนว่า G21 หรือ P21)

## Code
* Library = Adafruit SSD1306

```
#include <DHT.h>
#include <Wire.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>

#define DHTPIN 4       // ESP32 GPIO4 connected to the DHT11 data pin
#define DHTTYPE DHT11

#define SCREEN_WIDTH 128 // ความกว้างหน้าจอ (พิกเซล)
#define SCREEN_HEIGHT 64 // ความสูงหน้าจอ (พิกเซล)

// กำหนด Address ของจอ I2C (ส่วนใหญ่คือ 0x3C)
Adafruit_SSD1306 display(SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, -1);

DHT dht(DHTPIN, DHTTYPE);

void setup() {
  Serial.begin(115200);
  Serial.println(F("DHT11 test"));


  pinMode(5, OUTPUT);

  // เริ่มต้นการทำงานของจอ OLED
  if(!display.begin(SSD1306_SWITCHCAPVCC, 0x3C)) { 
    Serial.println(F("ไม่พบหน้าจอ SSD1306"));
    for(;;);
  }

  display.clearDisplay();              // ล้างหน้าจอ
  display.setTextSize(2);              // ขนาดตัวอักษร
  display.setTextColor(SSD1306_WHITE); // สีตัวอักษร
  display.setCursor(10, 25);           // ตำแหน่ง (X, Y)
  display.println("Hello ESP32");      // ข้อความที่ต้องการแสดง
  display.display();  

  dht.begin();
}

void loop() {
  // DHT11 needs at least 1 second between reads; 2 seconds is safer
  delay(2000);

  float humidity = dht.readHumidity();
  float tempC = dht.readTemperature();
  float tempF = dht.readTemperature(true);

  if (isnan(humidity) || isnan(tempC) || isnan(tempF)) {
    Serial.println(F("Failed to read from DHT11 sensor!"));
    return;
  }

  float heatIndexC = dht.computeHeatIndex(tempC, humidity, false);

  Serial.print(F("Humidity: "));
  Serial.print(humidity);
  Serial.print(F("%  Temperature: "));
  Serial.print(tempC);
  Serial.print(F("°C / "));
  Serial.print(tempF);
  Serial.print(F("°F  Heat index: "));
  Serial.print(heatIndexC);
  Serial.println(F("°C"));

  if (tempC > 25) {
    digitalWrite(5, HIGH);
  } else {
    digitalWrite(5, LOW);
  }

  // Show in LED Display
  display.clearDisplay();  
  display.setTextSize(2);
  display.setTextColor(SSD1306_WHITE);
  display.setCursor(10, 25);

  // Format float to 2 decimal places
  display.print(tempC, 2); 
  display.print(" C");
  display.display();
}

```

