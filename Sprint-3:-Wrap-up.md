## Deliverable Statement:

This sprint was focused on the further investigation of snort, as well as the creation and basic implementation of an automated (or semi-automated) tool for updating snort session bypass rules to allow for high bandwidth traffic to bypass the snort IDS. Though initially I had hoped to have a more robust solution by this sprint's end, this proved to much more difficult than I had hoped. That said, there was decent progress against our original goals and I have gained a significantly more in depth understanding of snort and pfsense. This information will be important moving forward as next sprint will be focused on making everything run smoothly as well as improving upon the system already in place.  

## Initial Goals:

* Gain a better understanding of all snort features

* Ensure built in IDS is functioning

* Discover a method for updating trusted connections automatically

* Implement automatic session bypass tool 

## Progress

### Snort Features.

This section will not be exhaustive as snort has quite a few features. For this reason, I have chosen a few features that think may be useful for my project and have outlined them below. This will not be an installation or configuration guide either but may include some of the more unique issues I faced with each feature.

[Snort Features](https://github.com/Benjamin-Whitcomb/Capstone/wiki/Snort-Feature-Overview)


### Make sure its working

It is working, we managed to start seeing some alerts coming from both the WAN and LAN interfaces so I'm confident snort is working as I had hoped.

### Discover Method

The first steps to making this work is to actually find a way to interface with snort via scripts and or the command line. Luckily this is fairly easy as snort can be accessed directly through our pfsense's command line. My first goal was to simply change snort rules with a bash script that accepts user input and automatically goes about adding a host to the pass list. After this, the plan is to engage with the snort alerts to trigger these changes. To do this I will have another script that will parse the alert files and look for certain flags to then add a specific address to the pass list, and possibly remove that same address after a certain time, or after some other event. This has proven a bit mroe complicated as most command line configuration for snort is done by editing text files.

### Implementation

Unfortunately this has proven to be much more complicated than I had initially hoped and progress has been much slower than anticipated. With this being said, I don't have a finished script for adding pass list hosts and im still struggling with file paths and things of that nature. Moving forward I certainly plan to power through this and at the very least have some kind of basic method of interfacing with snort outside of the gui. Once that is achieved I believe the way forward will be much easier as it is a simpler task once I figure out a basic method.  