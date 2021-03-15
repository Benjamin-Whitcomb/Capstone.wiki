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

Once completed each of the rulesets we enabled before should show an Md5 hash as well as the date and time the rules were updated.

# Interfaces

In order for snort to work, we need to set which interface it is listening on. In our test network, we have only one outward facing interface and that is the WAN interface, so we will set that to be our snort interface.

To do this we need to navigate to the interfaces tab of the snort menu. Here you will see a green add button. Click this and we can begin configuration of the new interface.

Simply choose the desired interface here and click save at the bottom.

Now you should notice that all the tabs have changed to the name of your chosen interface. Navigate to the * Categories tab and enable the rules you would like to load at startup. I decided to enable all rules to best showcase the efficacy of the service.
 
![image](https://user-images.githubusercontent.com/47860616/111087988-45f0d180-84fb-11eb-8528-01f4b96ffd54.png)

Finally we need to activate the interface which can be done by simply clicking again on the snort interfaces tab. Here simply click the blue 'play' button and a gear will begin turning to signify the interface starting up. A green check signifies a started interface.

![image](https://user-images.githubusercontent.com/47860616/111088164-3f168e80-84fc-11eb-8ab7-ec81fac973e4.png)

# Pass Lists and interface variables (Basic Session Bypass)

Before anything we need to create an alias for our allowed hosts. To do this go to firewall --> Aliases and click add.

Here simply make and add your trusted host IP addresses. This isnt the best way to add something like YouTube or Netflix, but instead for remote servers or hosts you trust.

![image](https://user-images.githubusercontent.com/47860616/111089109-c36b1080-8500-11eb-8969-d56e8208333b.png)

I just used another windows machine on another virtual network for this.

Using the WAN variables tab we can set the typical servers you would expect to be making traffic on your network. Things like DNS and FTP server can be set here in order to reduce load on the server and increase speeds. I didnt set any as I dont have a very complex network and pfsense is already acting as a DNS forwarder.

Pass lists allow for a more detailed customization of what to let through. These are lists of IPs that will NEVER be blocked, so be sure they are safe. This is also a way to increase speeds through the IDS. Things like youtube and netflix are decent choices here as streaming video is often negatively impacted when put through an IDS due to the nature of video streaming.

First we need to make a list. I chose to add our WAN gateways and local networks as well as the WAN DNS servers. This should help speed up typical browsing activity without reducing security much. Choose the alias we made earlier and all should be ready to go.

![image](https://user-images.githubusercontent.com/47860616/111088703-d250c380-84fe-11eb-8c0a-49bc8618505d.png)





 


