**References**

FW on Board |  GCODE 
------------ | -------------  
Repetier | https://github.com/luc-github/Repetier-Firmware-0.92/blob/master/src/ArduinoDUE/Repetier/Repetier.ino#L39-L144 
Marlin | http://www.marlinfw.org/articles/gcode/overview.html 
Smoothieware | http://smoothieware.org/supported-g-codes 
Reprap | http://reprap.org/wiki/G-code 

<HR>
**Temperature query**

FW on Board |  GCODE | Answer | Note | Supported ? 
------------ | ------------- | ------------- | ------------- | ------------- 
Repetier |  M105 | T:24.59 / 0 B:29.17 / 0 B@:0 @:0 T0:24.59 / 0 @0:0 T1:25.68 / 0 @1:0   | T and T0 are E0, T1 is E1, B is bed | Yes 
Marlin | M105 | ok T:25.8 /0.0 B:26.1 /0.0 T0:25.8 /0.0 T1:25.5 /0.0 @:0 B@:0 @0:0 @1:0 |T and T0 are E0, T1 is E1, B is bed | Yes
Smoothieware | M105 | ok T:25.6 /0.0 @0 T1:24.5 /0.0 @0 B:25.7 /0.0 @0 | T is E0, T1 is E1, B is bed | Yes
Reprap |  | 
<HR>
**Position query**

FW on Board |  GCODE | Answer | Note | Supported ? 
------------ | ------------- | ------------- | ------------- | ------------- 
Repetier |  M114| X:0.00 Y:0.00 Z:0.000 E:0.0000 | | Yes
Marlin | M114| X:0.00 Y:0.00 Z:0.00 E:0.00 Count X: 0 Y:0 Z:0 | | Yes
Smoothieware | M114| ok C: X:0.0000 Y:0.0000 Z:0.0000 E:0.000 |  | Yes
Reprap |  | 

<HR>