# Deliverable Statement:

The purpose of this sprint was to engineer a way to change and update the underlying snort rules and pass lists in order to achieve some level of automated session bypass for connection that needed to skip the IDS for improved speeds during the connection. This was achieved in some respect but fell short of the ultimate goal that was originally hoped for. Due to the way in which the data is stored and modified for these snort rules, continuing further would only prove to be vastly more complicated and time consuming that simply using the already present GUI to make these rule updates manually. That said I was able to create a short script that can modify specific aspect of the snort ruleset through crude user input. The remainder of this page will work to explain what I have been able to achieve and explaining why I came to the decision regarding not going any further with this project.

# Initial Goals: 

* Bash Script that accepts user input and modifies snort rules

* Implement method for accepting input back from snort ('see' snort activity)

* Use snort input to reactively change rules automatically ( react to snort activity )

# Progress:

As stated above in the deliverable statement not all goals were met. The first goal was completed however and I have a short script that is capable of adding entries to the pass list. As of now users would need to identify a new connection via snort or otherwise and manually input the desired pass-list rule into the script to have updated. This is of course much more complicated than simply using the pfsense GUI to do the same.

[Snort file system and command line modification.](https://github.com/Benjamin-Whitcomb/Capstone/wiki/Snort-File-system-and-Command-Line-Modification)

The remaining goals were found to be overly complex and ultimately each version of this project was more complicated from a user and developer standpoint than the already existing tools provided by snort and pfsense. More detail will provided in the below postmortem section.

[Port Mortem](https://github.com/Benjamin-Whitcomb/Capstone/wiki/Post-Mortem)