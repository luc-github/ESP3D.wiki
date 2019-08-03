# Where to connect ESP on RAMPS 1.4/Re-ARM
Ramps 1.4 can be used on Arduino Mega (repetier/marlin) and Re-ARM for ramps boards (smoothieware/marlin)
![](https://github.com/luc-github/ESP3D/blob/master/images/RAMPS1.4/RAMPS.PNG)

Alternative pins if use Re-ARM (J4/UART port)

![](https://i.ibb.co/cDMKGbK/Screenshot-20190803-022151.png)

NOTE: The J4/UART port uses Vcc +5v pin. if you use a ESP-01 (ESP8266), make sure you use a level-shifter, or one breakout PCB like this, wich include a 5v->3.3v LDO conversor

![](https://www.keyestudio.com/u_file/1901/products/11/ff587ce89a.jpg)
more info about the Breakout PCB: https://www.keyestudio.com/keyestudio-esp-01s-wifi-to-serial-shield-module-for-arduino-esp8266-wifi-p0499-p0499.html
