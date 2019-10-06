# Hardware Connection with pi

Reference:

[https://learn.adafruit.com/adafruits-raspberry-pi-lesson-11-ds18b20-temperature-sensing/hardware](https://learn.adafruit.com/adafruits-raspberry-pi-lesson-11-ds18b20-temperature-sensing/hardware)

I have used the below reference and it works:
[https://thepihut.com/blogs/raspberry-pi-tutorials/18095732-sensors-temperature-with-the-1-wire-interface-and-the-ds18b20](https://thepihut.com/blogs/raspberry-pi-tutorials/18095732-sensors-temperature-with-the-1-wire-interface-and-the-ds18b20)


DS18B20 will be able to communicate through one data line.
- Data Line (Yellow) - pi GPIO4
- Vcc (Red) - pi 3V3
- GND (Black) - pi GND

Enable the 1-wire configuration in pi using putty - "sudo raspi-config" -> Interface configurations -> 1-Wire
