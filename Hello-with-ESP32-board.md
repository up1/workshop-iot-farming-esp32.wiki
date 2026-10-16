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
  delay(5000);            // รอ 5 วินาที
  digitalWrite(2, LOW);   // ปิด LED
  delay(1000);            // รอ 1 วินาที
}
```

## Verify/Compile -> Upload to ESP32
```
Sketch uses 257884 bytes (19%) of program storage space. Maximum is 1310720 bytes.
Global variables use 22100 bytes (6%) of dynamic memory, leaving 305580 bytes for local variables. Maximum is 327680 bytes.
esptool v5.3.1
Serial port /dev/cu.usbserial-A5069RR4:
Connecting.....
Connected to ESP32 on /dev/cu.usbserial-A5069RR4:
Chip type:          ESP32-D0WD-V3 (revision v3.1)
Features:           Wi-Fi, BT, Dual Core + LP Core, 240MHz, Vref calibration in eFuse, Coding Scheme None
Crystal frequency:  40MHz
MAC:                38:3e:51:71:59:7c
```

## Serial monitoring
* Tools -> Serial monitor


