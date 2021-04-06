# Notable Snort Features

### Alerts

Alerts are of course a huge part of snort and could possibly be used to interact with future scripts in order to automate the session bypass functionality I hope to create. 

Alerts appear in the snort section of your pfsense dashboard. 

![image](https://user-images.githubusercontent.com/47860616/113753707-6a942f80-96dc-11eb-8f13-de673cc65b55.png)

Each log shows the date and time it was generated, the protocol, source and destination IP addresses and a description of the threat. The magnifying glass icon will perform a reverse dns lookup of the address, while the plus icon automatically adds that alert to a suppress list. If the alert results in a block, there will be a trash icon, which will remove those addresses from that list.

The SID column also has a few icons, the plus will add the SID to a suppress list and the x icon will disable the enforcing ruleset associated with the alert.

### Suppress Lists.