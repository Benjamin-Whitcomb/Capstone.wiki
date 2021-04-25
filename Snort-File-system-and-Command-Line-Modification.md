In this section I will explain the overarching file structure of snort's rule lists and other important configuration directories. This will also act as a quick look at how I was able to achieve what I did, and how one could possibly achieve the previously planned steps in my project.

# File Structure.

When using freebsd, snort can be found at _/usr/local/etc/snort_

![image](https://user-images.githubusercontent.com/47860616/116008974-febf2b80-a5e4-11eb-8fea-05cc45f5eec4.png)

There are a few important files and directories here for the purposes of my project. The main ones being the two directories ending in em0 and em1. These are the two directories that contain information regarding each individual interface that snort is currently on. Within these two folders are the same few configuration files that allow us to modify our snort rules. 

![image](https://user-images.githubusercontent.com/47860616/116009151-eac7f980-a5e5-11eb-83cc-7bc37a2d07e4.png)

Much of these files and directories are meta data that we cant use in our goals. _attribute_table.dtd_ maps the attribute values so that snort can use them properly

![image](https://user-images.githubusercontent.com/47860616/116009421-8a39bc00-a5e7-11eb-9a87-c4f5fd69bcb8.png)

_classification.config_ is a list of rule classifications
 
![image](https://user-images.githubusercontent.com/47860616/116009449-c9680d00-a5e7-11eb-87cb-11096bda17d8.png)

gen-msg, default, file magic, sid-msg, reference, and unicode.map all contain similarly written meta data that has little use to us. The important files and directories are:

_preproc_rules_

_rules_ 

_threshold.conf_

### preproc_rules

![image](https://user-images.githubusercontent.com/47860616/116009999-6f1c7b80-a5ea-11eb-8516-84f3ae698f75.png)

This file contains the base rules for snort's preprocessor. This means these rules are applied quickly before the real IDS systems look over the incoming packets. As you can see, the syntax is still in the style of the other metadata folders. This means it is very tedious for a user to input any kid of rules without some kind of assistance from an external tool. This is the main system I used to create a script. The script simply appends a new rule to the end of the list, which can be removed after the desired connection closes with the same script. This requires the user to cross reference other snort documentation however due to the unintuitive syntax.

This is the same for decoder rules, sensitive data rules are empty as of now as I haven't configured any rules for this feature of snort.

### rules

This folder contains the more general rules for the interface. However the two files within are blank due to me not configuring these rules per interface but instead allowing for the main snort rules to be inherited by each interface.

### threshold.conf

This config file allows for the suppression of alerts based on a certain threshold. This is something that could be used to further improve the script by allowing alerts to be suppressed on command without totally allowing the connection through. This is something you would want to do if you decided to permanently include a trusted connection without totally ignoring the traffic from it.

### main rules

This folder contains each ruleset that we have downloaded for snort and is used to apply to both interfaces at this point.

![image](https://user-images.githubusercontent.com/47860616/116010422-d63b2f80-a5ec-11eb-84be-c75c45607184.png)

Each of these .rules files contains similar rules to the other config files discussed above. This of course allows for the same kind of simple modifications with my script by simply changing the file being modified. I could easily request user input for the file to make this more possible.







 

