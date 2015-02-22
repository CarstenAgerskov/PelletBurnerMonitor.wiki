### First install the Python libraries:
* pySerial-2.7
* google data api gData 2.0.18
* requests-2.5.1

Since the Raspberry are dedicated to running the PBMonitor, I used system wide install by issuing the command ‘sudo python setup.py install’ in the unpacked root folder of each library.

The library:
* Instapush

is needed as well. Download and instructions on https://instapush.im 

### Then install the PBMonitor
In the home folder for pi on my Raspberry I have created a folder named PBMonitor, and copied all Python files (.py) to that folder. The ‘PBMonitor.config.template’ file is also copied to the PBMonitor folder, and then it is renamed to ‘PBMonitor.config’.

The PBMonitor.config must be changed according to the desctiption in [[Pushing notifications to your phone with Instapush]] and [[Set up Google sheet and OAuth 2, and prepare for use]]

It is possible to run the PBMonitor manually by issuing the command ‘python PBMonitor.py’ in the PBMonitor folder.

To make the PBMonitor start when the Raspberry boots, put the start command in /etc/rc.local. It is done by editing using 'sudo nano /etc/rc.local' then adding the following line just before the last line 'cd /home/pi/PBMonitor; python PBMonitor.py &'. The last line should be 'exit 0'.

