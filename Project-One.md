### Deliverable Statement:

The goal of this project was to get he wheels turning on White-Box Switching. As such the initial plan was to have a physical environment with a custom white box switch connecting various devices on a small demonstration network. This unfortunately was not possible due to issues outside my control. Access to physical hardware was limited and because of this a physical switch was not available. This changed to focus to a virtual environment which also proved limiting in that VMWare doesn't have any way to use a virtual machine as a virtual switch, which means testing the OS is near impossible in a virtual environment.

### Objectives (Initial):

* Research and find an appropriate operating system for this bare metal switch experiment

* Install and Basic Configuration of chosen OS (Virtualized)

* Install on Hardware

* Create small demo network

### Objectives (reworked):

* Research and find an appropriate operating system for this bare metal switch experiment

* Install and Basic Configuration of chosen OS (Virtualized)

* Create as much functionality as possible virtually (Don't necessarily need connectivity to configure) 

   * Ports

   * Bridge Ports

   * Vlans

* Attempt virtual network

**Shift to more of a layer 3 project using open-source router or open firewall OS with Protectli Vault (https://protectli.com/) hardware - we have some of these and can get more as they are quite affordable.**

### Technical Documentation:

Unfortunately, as suggested in my initial statement, the technical side of things was unable to be entirely fulfilled in this design project.

That said, I will describe the installation process and basic configuration steps and point out some similarities and differences between Cumulus and Cisco OS.

**Install**

Essentially the easiest install possible.

Cumulus allows you to download a VMWare image, download this open it, and customize your VM settings. 

![image](https://user-images.githubusercontent.com/47860616/96374307-f66ecb00-113f-11eb-85af-784de6f0585f.png)

An iso can also be downloaded for hardware install.

**Basic Configuration**

After Install, Login.

Default user is cumulus (you must use this user)

In Cumulus Linux 3.7.11 and earlier the password is

CumulusLinux!

in later versions the password is

cumulus

You must change the password on initial login.

Configuration steps are similar to cisco switches with a few changes to syntax.

Cumulus can be managed via serial console, as well as over the network.

For network management, a management port must be configured.

![image](https://user-images.githubusercontent.com/47860616/96374611-bc062d80-1141-11eb-9829-9c201cbc2e0e.png)

**note**: net pending and net commit are similar to cisco (and also vyos) and are required after all configuration changes.

_net add hostname_

this sets the hostname

_sudo dpkg-reconfigure tzdata_

will set the timezone

**Adding interfaces**

You must add all physical interfaces manually using

net add interface swp1-x

where x is the number of the last interface on your physical device (or virtual)

_net show interface all_ will show all interfaces you have added, their state and other information.

![image](https://user-images.githubusercontent.com/47860616/96374762-b826db00-1142-11eb-93c9-196571de1497.png)

bridge ports can be set with

_net add bridge bridge ports swp1_

_brctl show_ to show bridge ports and config

![image](https://user-images.githubusercontent.com/47860616/96374855-5ca91d00-1143-11eb-82a5-60a030ba5371.png)

**Cumulus does layer 3**

_net add interface swp1 ip address 10.1.1.1/30_

to add an ip to a bridge port, you must add it to a vlan (the vlan command is also how you add a normal port to a vlan without the ip part)

![image](https://user-images.githubusercontent.com/47860616/96375063-c7a72380-1144-11eb-97e5-65120f34f586.png)

### Tasks

Research: not much to talk about in this regard. Cumulus OS jumped out as a good candidate immediately and only got more attractive as the options become clearer. Most importantly, Cumulus had a free version while many other options did not. This made the choice easy as regardless of choices, a free testing option made the most sense in this use case. 

Install on VM: This was very easy and honestly wasnt even a step, just creating anew machine and doing initial config.

Basic config: Very easy as well, essentially cisco with a linux flair.

Attempt Virtual network:

This one was the fun one. So initially I thought I could simply create virtual networks with only the switch and hosts on them basically simulating a physical cable. However this ended up not working at all due to the way VMWare handles these virtual networks. As much as I tried VMWare always ended up having its own virtual switch and because of this, testing wouldn't really mean anything as I could never be sure if the switch functionality was coming from VMWare of CumulusOS.   



### Outcomes

Not much was achieved unfortunately on the technical side of things, however a lot can be learned from this experience moving forward. The first three or so objectives went without much issue but trying to make a virtual network proved impractical and irrelevant to my experiments. The experience with the OS I did have however was fairly enlightening. The functionality is all there, and if connected to a network I expect it would function very well compared to other options. This being the case, if a network admin required the flexibility of bare-metal and a Linux OS, then this would be a great option. The price side of things don't seem as promising as I had originally hoped but the freedom that comes with this method is still a great benefit to those who need it. 

[References](https://github.com/Benjamin-Whitcomb/Capstone/wiki/References)





