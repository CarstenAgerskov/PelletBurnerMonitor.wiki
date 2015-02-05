Log in on https://instapush.im

Select the tab Apps and push “Add Application”
Set application title to: ‘PBMonitor’
On the ‘events’ tab click ‘Add events’
Set ‘Event Title’ to: ‘Alarm’
In the ‘Trackers’ field, type ‘status’ then return. Then type ‘time’ and return. Now two trackers are displayed.
In the ‘Push Message’ field type: Alarm {status} at {time}

It should look like this:

![](Images/InstapushDefineEvent.jpg)

Create another event whit the attributes:
Event Title: PBMonShutDown
Trackers: status time
Push Message: PB Monitor stopping {status} at {time}

Create yet another event whit the attributes:
Event Title: PBMonError
Trackers: status time
Push Message: PB Monitor error at {time}:  {status}

The events should look like this:

![](Images/InstapushEvents.jpg)

Click on the ‘Basic info’ tab. Here you can see the Application ID and the Application Secret to put in the PBMonitor.config file, in the [Instapush] section.

On your phone, tablet or whatever device, install the Instapush app.
Log on with the same credentials as on https://instapush.im.
Your configurations above should be visible.

The Python program is now able to push notifications.