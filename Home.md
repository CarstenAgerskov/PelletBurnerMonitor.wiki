#Monitoring a Pellet Burner
This project is a monitoring device for my Pellx pellet burner.
It is work in progress, the documentation may be out of synch with code repositories. Part of the code is not tested.

### Features:
* Push notification to smartphone in case of alarm
* Report run state with a time stamp: Stand By, Starting, Low Power, High Power
* Push run state and time stamps to google sheet

### Planned features:
* Live dashboard using google services
* Detecting auger run time
* Shut down Raspberry using a push button 

### Design goal:
The monitoring does not require any changes to to existing Pellx control panel.

### Principle:
The Pellx control panel is quite simple, and does not provide a computer interface. It uses a number of LED’s to indicate its run state. There is only one electrical output available, which is the alarm.

An arduino is used for receiving and interpreting the status and alarm. A Raspberry Pi is used for wifi/internet access and associated software.

The alarm of the Pellx is a simple relay, which is connected when there is no alarm. This can be read directly by a digital pin on the arduino. The build in pull up resistor is used to pull the signal high when not connected.

The LED status on the Pellx monitor is sensed using photoresistors, and a simple voltage divider read by the arduino analog input.

The arduino interprets all input data. In particular the photoresistor read out may contain false readings, these are filtered by the arduino. The arduino sends status updates and alarms to the Raspberry as text over the USB serial line.

The Raspberry runs a Python program that listens on the USB serial line. State changes are saved to a file with their time stamp. In case of an alarm the Python program calls a web service via the internet, at Instapush.im. Instapush is a service that provides notifications to smart devices. On the smart phone the Instapush is installed, and this way alarms are sent to the smart phone as a notification. 

