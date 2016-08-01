**References**

FW on Board |  GCODE 
------------ | -------------  
Repetier | https://github.com/repetier/Repetier-Firmware/blob/master/src/ArduinoDUE/Repetier/Repetier.ino#L39-L151 
Repetier for Davinci | https://github.com/luc-github/Repetier-Firmware-0.92/blob/master/src/ArduinoDUE/Repetier/Repetier.ino#L39-L144 
Marlin | http://www.marlinfw.org/articles/gcode/overview.html 
Marlinkimbra |https://github.com/MagoKimbra/MarlinKimbra/blob/master/Documentation/GCodes.md 
Smoothieware | http://smoothieware.org/supported-g-codes 
Reprap | http://reprap.org/wiki/G-code 

<HR>
**Temperature query**

FW on Board |  GCODE | Answer | Note | Supported ? 
------------ | ------------- | ------------- | ------------- | ------------- 
Repetier |  M105 | T:24.59 / 0 B:29.17 / 0 B@:0 @:0 T0:24.59 / 0 @0:0 T1:25.68 / 0 @1:0   | T and T0 are E0, T1 is E1, B is bed | Yes 
Marlin | M105 | ok T:25.8 /0.0 B:26.1 /0.0 T0:25.8 /0.0 T1:25.5 /0.0 @:0 B@:0 @0:0 @1:0 |T and T0 are E0, T1 is E1, B is bed | Yes
MarlinKimbra | M105 | ok T:26.4 /0.0 B:26.3 /0.0 T0:26.4 /0.0 T1:26.3 /0.0 @:0 B@:0 @0:0 @1:0 |T and T0 are E0, T1 is E1, B is bed | Yes
Smoothieware | M105 | ok T:25.6 /0.0 @0 T1:24.5 /0.0 @0 B:25.7 /0.0 @0 | T is E0, T1 is E1, B is bed | Yes
Reprap | M105 | ??? | | TBC 
<HR>
**Position query**

FW on Board |  GCODE | Answer | Note | Supported ? 
------------ | ------------- | ------------- | ------------- | ------------- 
Repetier |  M114| X:0.00 Y:0.00 Z:0.000 E:0.0000 | | Yes
Marlin | M114| X:0.00 Y:0.00 Z:0.00 E:0.00 Count X: 0 Y:0 Z:0 | | Yes
MarlinKimbra | M114| X:0.00 Y:0.00 Z:0.00 E:0.00 Count X:0 Y:0 Z:0 | | Yes
Smoothieware | M114| ok C: X:0.0000 Y:0.0000 Z:0.0000 E:0.000 |  | Yes
Reprap | M114 | ??? | | TBC

<HR>
**SD Card file list**

FW on Board |  GCODE | Answer | Note | Supported ? 
------------ | ------------- | ------------- | ------------- | ------------- 
Repetier |  M20 | Begin file list<br>sample1.g 599<br>MYFOLDER/<br>End file list<br> | filename and size, folder name end with / | Yes
Marlin | M20 | Begin file list<br>CURA~1.GCO<br>/MYFOLDER/CURA~1.GCO<br>End file list | only filename, folder name start with / | TBC
MarlinKimbra | M20 | Begin file list<br>cura.gcode<br>MYFOLDER/<br>MYFOLDER/cura.gcode<br>End file list | only filename, folder name end with / | Yes
Smoothieware | M20 | Begin file list<br>myfolder/<br>config.txt<br>End file list | only filename, folder name end with / | Yes
Reprap | M20 | ??? | | TBC 

<HR>