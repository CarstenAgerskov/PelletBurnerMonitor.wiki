In short. Open the .ino file, compile and upload to Arduino using your IDE.
It may be neccesary to change the thresholds.

A better explanation is on the way here.

### Adjusting the thresholds.
The thresholds are set in the code as 'define' values, in the file PBMonitor.ino file.
A few commands are available to find the right threshold. The commands can be sent to the Arduino over the USB serial line, for instance using the Monitor in the Arduino IDE. The commands are:

* setStandByThreshold \<value\>
* setLowPowerThreshold \<value\>
* setHighPowerThreshold \<value\>
* status

The status command lists the analog values read from the three photo-resistor sensors. When the Pellx Pellet Burner is in standby the Stand By LED is on, the other LEDs are off. In this state the status command vill give a good indication of the threshold, it should be between value read from the Stand By sensor, and the other sensors.
The set.... commands will set the threshold temporary, until the next reset of the Arduino. They are uset to try out settings. When the correct settings are found the thresholds are edited in the PBMonitor.ino file, and the Arduino code is recompiled and uploaded to the Arduino.

 