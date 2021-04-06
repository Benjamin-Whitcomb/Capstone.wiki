# Notable Snort Features

### Alerts

Alerts are of course a huge part of snort and could possibly be used to interact with future scripts in order to automate the session bypass functionality I hope to create. 

Alerts appear in the snort section of your pfsense dashboard. 

![image](https://user-images.githubusercontent.com/47860616/113753707-6a942f80-96dc-11eb-8f13-de673cc65b55.png)

Each log shows the date and time it was generated, the protocol, source and destination IP addresses and a description of the threat. The magnifying glass icon will perform a reverse dns lookup of the address, while the plus icon automatically adds that alert to a suppress list. If the alert results in a block, there will be a trash icon, which will remove those addresses from that list.

The SID column also has a few icons, the plus will add the SID to a suppress list and the x icon will disable the enforcing ruleset associated with the alert.

Importantly, there is an option to download a list of these alerts, which will likely be my method of interfacing with the snort systems with scripts.

### Suppress Lists.

Suppression lists are mainly used to avoid false positives by suppressing alerts from known safe addresses. This is something that will likely be modified with future version of the bypass scripts.

![image](https://user-images.githubusercontent.com/47860616/113755439-4df8f700-96de-11eb-93d8-09bd44dcccba.png)

Suppression offers a method for reducing false positives while still inspecting network traffic as it passes. Unlike disabling a rule entirely, suppression lists still inspect the network traffic, but simply don't send an alert. This can be advantageous for certain applications but can also be unneeded as it puts stress on the server. This is something that might prove useful in automation as the continued monitoring of the connection will be needed if I want to block the connection again when its no longer needed.  

### OpenApp ID

OpenApp ID is an application layer plugin that can identify network traffic based on the application being used. This can improve the information you end up receiving through logs. For this to work however you must have snort on not only the WAN but also the LAN interface. Enabling and using OpenApp ID requires a little more work than the other features I highlighted. This could be a great tool for identifying safe traffic that may need to be added to a pass list. 

Setting up the interface is the same as it was with the WAN interface, however when configuring the new interface we need to enable the appID functionality.

![image](https://user-images.githubusercontent.com/47860616/113759012-961a1880-96e2-11eb-9a56-eec18037eeaa.png)

After this feature is properly installed, alerts should now show the application they are using if they end up being detected by snort.

![image](https://user-images.githubusercontent.com/47860616/113759196-cf528880-96e2-11eb-8e33-26b2cc22100e.png)

    
 