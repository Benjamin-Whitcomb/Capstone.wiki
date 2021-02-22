Deliverable Statement:

This sprint was focused mainly on researching and defining a way forward for the rest of the semester. I also planned to create a working tests environment which was initially going to be physical but is now virtual. 

##  Initial Goals:

* Create physical test environment.

* Research Way forward.

## Progress:

### Create physical test environment:

With the new shift towards a more software focused project, I have decided that doing much of the next few sprints virtually will be much easier and practical than continuing with the protectli vault. This will allow me to much more easily switch between operating systems such as pfsense and Vyos as well as any others that may be needed for the new plans. The vault was and is a cool piece of hardware but ultimately does not fit into this stage of the project, though later down the line it may be interesting to use. For this deliverable I will be able to show both a virtualized version of Vyos and Pfsense with the progress made towards the various other plans which will be detailed below.

### Research Way forward:

This is the bulk of this sprint and I will be discussing what each possible project direction as well as possible implementations of each. Finally I will be discussing my progress towards each of these in my initial viability testing.

**Dynamic Rule Updates:**

Overview:

Dynamic Rule updates are a method for blocking known bad IPs automatically based on a universal list of known bad actor IP addresses. This allows systems administrators to block known bad IPs without having to manually update a router's blacklists every time a new bad actor is identified.

Implementation:

There are a few methods for doing this and many are very straight forward. Pfsense has an addon called pfblockerng that does this automatically. This add on allows you to subscribe to up-to-date IP lists which are pulled from the internet to the firewall in order to keep an updated list. 

[pfblockerng install and configuration ](https://github.com/Benjamin-Whitcomb/Capstone/wiki/pfblockerng)


**Session Bypass**

Overview:

Often times a firewall can be a bottleneck for connections that require a high bandwidth as the firewall has to check the information being sent before it is allowed through to the network. One way we can avoid this issue is by allowing trusted connections to bypass the firewall systems to increase transfer speeds and reduce strain on the firewall itself.

Implementation: There dont seem to be many straight forward implementations of this functionality, the nest few sprints will be dedicated to finding and implementing a rudimentary version of this. 

**Graylisting** 

Overview:

Graylisting is a way of 'soft-blacklisting' typically used in mail servers that will deny an initial email if the email comes from a non-reputable source (basically anything that isn't a well known mail provider ie. google, yahoo) and then allow the second message. The idea behind this is that most spam mailers wont persist past the first message as it is a waste of their time. This in theory should reduce the number of spam messages being received by the end user.

Implementation:

This doesn't seem to be something that I would find all that interesting or widely useful in my own day to day so I would like to put it on the backburner for the time being and possibly look into it if there is some free time in the next few weeks.

[References](https://github.com/Benjamin-Whitcomb/Capstone/wiki/References)
