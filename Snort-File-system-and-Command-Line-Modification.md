In this section I will explain the overarching file structure of snort's rule lists and other important configuration directories. This will also act as a quick look at how I was able to achieve what I did, and how one could possibly achieve the previously planned steps in my project.

# File Structure.

When using freebsd, snort can be found at _/usr/local/etc/snort_

![image](https://user-images.githubusercontent.com/47860616/116008974-febf2b80-a5e4-11eb-8fea-05cc45f5eec4.png)

There are a few important files and directories here for the purposes of my project. The main ones being the two directories ending in em0 and em1. These are the two directories that contain information regarding each individual interface that snort is currently on. Within these two folders are the same few configuration files that allow us to modify our snort rules. 

![image](https://user-images.githubusercontent.com/47860616/116009151-eac7f980-a5e5-11eb-83cc-7bc37a2d07e4.png)

Much of these files and directories are meta data that we cant use in our goals. attribute_table.dtd maps the attribute values so that snort can use them properly, _classification.config_ is a list of rule classifications, 
