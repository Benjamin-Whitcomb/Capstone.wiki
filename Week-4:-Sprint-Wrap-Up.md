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

