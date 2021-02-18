# Installation

pfblockerng is an addon that can be installed directly through the pfsense package manager as well as configured directly through the pfsense gui.

To begin the installation, navigate to system --> package manager --available packages and search for pfblockerng-devel.

![image](https://user-images.githubusercontent.com/47860616/108283570-7d18d080-7151-11eb-9352-8702c71502c3.png)

You should now see a new tab under firewall called pfblockerng, this is where we will be finishing our final configuration.

![image](https://user-images.githubusercontent.com/47860616/108284163-b3a31b00-7152-11eb-8012-72ccb3aad7d0.png)

Once at the config menu, we need to enable the service if it isn't already. The first two checkboxes should be checked.

![image](https://user-images.githubusercontent.com/47860616/108285448-1ac1cf00-7155-11eb-82dd-ad6fe2904830.png)

After this we need to enable the actual meat of this add on and that is DNSBL. This is the tool that blocks the specified addresses based on the pools we subscribe to. To do this simply go to the DNSBL tab and check 'enable DNSBL'

![image](https://user-images.githubusercontent.com/47860616/108286524-3b8b2400-7157-11eb-80e6-b60395a1df2b.png)

Finally, we can chose which databases we want to subscribe to under the feeds tab.

![image](https://user-images.githubusercontent.com/47860616/108286637-70977680-7157-11eb-83b4-8d3d92ef6840.png)

Each of these predefined feeds is specialized for certain types of IP blocking. Some are for malware and other malicious sites, some allow for add blocking and others will block adult content. I decided to use the feodo blocker as it is a pretty basic list of botnet and malware addresses and covers a decent base of known malicious actors. You can click on each of the feeds to browse to each respective webpage which will give more details regarding what is being blocked and how often the lists are updated.

That's all for the basics. I would like to dig deeper into this in the coming sprints though I'm not sure how much can be done with this specific tool. So I don't think this will end up being the main focus of the project despite it being very useful.  



 

