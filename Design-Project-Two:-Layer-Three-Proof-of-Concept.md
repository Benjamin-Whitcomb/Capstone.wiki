### Deliverable Statement

The goal of this project was to switch gears from project one's layer 2 to a layer three white box project. With this is mind the goal of this project is to create a working demonstration network using either Pfsense or Vyos on a white-box router. In this case we will be using a Protectli four port bare-metal router. This proved to be a relatively simple task though it served well as a proof of concept moving forward into the second semester. This project was very simple, with limited router configuration, and a very small scale network for demonstration purposes. 

### Objectives 

* Research Possible OS and Hardware Combinations

* Install routing OS in virtual environment

* Install OS on hardware

* Create small test environment

### Technical Documentation

**OS Install**

Pfsense ended up being the winner here for a few reasons. 

One is that its free, Vyos requires some extra hoops to jump through before it can be used so Pfsense was just easier.

Second is that Pfsense actually has specific documentation on how to install the OS onto a Protectli router, so that made things simpler as well. Vyos also has a specific distro specifically for Protectli, but again it was behind a subscription.

**Pfsense Install**

**Unfortunately I wasnt able to screen grab most of this so bear with me, images are available on the official protectli installation documentation which will be in the sources section of this wiki.**

We are going to be installing this over the vga console cable, which is actually pretty cool.

First we need to download the proper installer and uncompress it.

![image](https://user-images.githubusercontent.com/47860616/99862593-5950e900-2b68-11eb-933b-9a9b1c05c148.png)

Once downloaded, burn the image to a USB storage device.

Now make sure you have a usb keyboard connected to the box and start it up. 

While the box is booting up, press delete on your keyboard to access the bios.

Once in BIOS go to the Advanced tab --> CSM configuration --> boot option filter and choose uefi only. After this save and exit BIOS.

Now plug in the usb drive and restart you machine.

That's it, the installation process should begin and after its complete you should be able to manage your Pfsense firewall through the GUI like normal!

Very simple install but very effective.

### Simple Config

I did some very simple configuration

After install, the first boot will present you with a few option. The first is VLANs, I chose not to set those up.

Second I did auto detect for the WAN and LAN interfaces. You need to connect to the interface to auto detect which is nice because I often have a hard time figuring out which interface is which.

I did the same for the LAN interface.

Once done with this the OS will finish up a few configuration steps and it should be ready to go. You should be able to access the browser GUI through the WAN interface address and configure away from there. 

For this project all I did was add an upstream gateway, dns, subnet, and addresses for the LAN. All the basics for simple network connectivity.

All thats left is to plug a host into the LAN port and call it a day.

### Tasks

* Research Possible OS and Hardware Combinations:

These kind of just fell into my lap, the hardware was what was available, and pfsense was the easiest choice given the situation. All went well and was a fairly cut and dry ressearch process.

* Install routing OS in virtual environment

Easy as can be, pfsense is a awesome software because of how easy it is to get going and off the ground. This was basically here just to make sure any OS I did choose would work at all, and that I wouldnt be super confused while I installed it on the hardware.

* Install OS on hardware

Also fairly straight forward though it is always fun to get wires plugged in and actually do some real networking work.

* Create small test environment

This was great to actually do. Most of what we do in classes here is virtual, which is great for learning especially when things get a bit more complex. That said its always nice to actually see what your doing and this was an opportunity for just that. There werent really any major hurdles other than trying to find a vga cable and a thumb drive.

### Outcomes

Project went smoothly and im happy with what I was able to achieve as it has set a nice precedent going forward as well as simply being a proof of concept. This served to prove what i wasnt to do is possible and not overly complex. This means I will be able to come up with some really fun projects for next semester without being bogged down to heavily in the super in depth OS level stuff that I thought might be the case with this kind of hardware.  





