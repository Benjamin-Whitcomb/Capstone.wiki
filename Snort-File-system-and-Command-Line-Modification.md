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

gen-msg, default, file magic, sid-msg, reference, and unicode.map all contain similarly written meta data that has little use to us. The important files and directories are 
_preproc_rules_, 
_rules_, 
_threshold.conf_


