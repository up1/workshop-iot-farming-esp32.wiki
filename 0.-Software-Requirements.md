# Software Requirements
* [Arduino IDE](https://www.arduino.cc/en/software/)
   * Install `ESP32 Board Manager` in Arduino IDE
     * Go to menu `Preferences → Additional Board Manager`
     * Add URL=`https://espressif.github.io/arduino-esp32/package_esp32_index.json`
   * Install ESP32 Board Package
     * Go to menu `Tools → Board → Board Manager`
     * Search with `esp32`
     * Choose `esp32 by Espressif Systems`
* [Arduino CLI](https://github.com/arduino/arduino-cli/releases)
  * [Getting start](https://arduino.github.io/arduino-cli/1.5/getting-started/)

```
$arduino-cli version
arduino-cli  Version: 1.5.2-rc.1 Commit: fef6e48df Date: 2026-07-23T11:12:51Z
```

List of board list
```
$arduino-cli board list         
Port                            Protocol Type              Board Name FQBN Core
/dev/cu.Bluetooth-Incoming-Port serial   Serial Port       Unknown
/dev/cu.KILBURNII               serial   Serial Port       Unknown
/dev/cu.QCYAilyPods             serial   Serial Port       Unknown
/dev/cu.XO-X33                  serial   Serial Port       Unknown
/dev/cu.debug-console           serial   Serial Port       Unknown
/dev/cu.usbserial-A5069RR4      serial   Serial Port (USB) Unknown
```