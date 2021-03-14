# Install 

Just as with the previous pfsense package the initial stages of installation are very easy. First we drop down the system tab --> and click package manager. From here we search for snort. We want this package:

![image](https://user-images.githubusercontent.com/47860616/111087308-5141fe00-84f7-11eb-8992-8085759d167f.png)

Once installed we can begin the basic configuration. This will be setting the default rules for the IDS and configuring logging and alerts for the system. 

To do this we need to navigate to snorts global settings. This can be found by going to the services dropdown --> snort --> global settings.

![image](https://user-images.githubusercontent.com/47860616/111087452-1ee4d080-84f8-11eb-8edd-f6bbb14cce51.png)

Once here, we have a few options. If you have created a user and/or have decided to subscribe to the snort rules, you should enable snort VRT.

For this demonstration I enabled snort GPLv2, ET open, and OpenAppID.

![image](https://user-images.githubusercontent.com/47860616/111087546-8bf86600-84f8-11eb-9f7e-b8a354509d83.png)

Next we need to configure auto-updates. This ensures that the IDS rule lists are up to date.

I decided to make it update daily. When selecting a time, it is recommended to choose a random minute interval within the hour you want in order to lessen the load on the rule update sites by reducing the number of simultaneous requests against the server.

The last important change on this page is going to be the Remove Blocked Hosts Interval. This is the amount of time suspicious or otherwise blocked connections will stay blocked. I chose 1 hour, though you could do longer or even never and manually review each blocked connection for maximum security.

![image](https://user-images.githubusercontent.com/47860616/111087674-4ab48600-84f9-11eb-8dd9-d08d91572f44.png)

Now you should head over to the updates tab and force an update.

![image](https://user-images.githubusercontent.com/47860616/111087839-3ae97180-84fa-11eb-89cf-03a7ff0ea41e.png)


# Interfaces

In order for snort to work, we need to set which interface it is listening on. In our test network, we have only one outward facing interface and that is the WAN interface, so we will set that to be our snort interface.

To do this we need to navigate to the interfaces tab of the snort menu. Here you will see a green add button. Click this and we can begin configuration of the new interface.
 

 


