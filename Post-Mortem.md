As eluded to in the technical snort file system section. This project ended up being much more complicated and ultimately unnecessary endeavor. There were two main issues that ultimately proved too difficult to overcome or circumvent being:

snort rule syntax

snort alert output format

### snort rule syntax

As displayed previously the syntax of the snort rules within the file system is difficult to read, long, and complicated with various inconsistencies that make automation in the ways I planned a difficult process. This was the most important factor in my choice to stop where I did. I thought of a few ways to make this process easier for the user but each proved far too large an undertaking to justify. In one way or another I would have to map certain rules to an alias so that users could input a simpler alias and update a more complex rule on the backend. This would require some kind of database or series of text files as well as creating a method for my program to parse this information. Both of these processes would require a significant time investment.

### snort alert output format

This was something that held up future plans and was something that made me stop before being able to take any input from snort itself. Similar to the way the rules are formatted, the snort alert logs are similarly long and complicated. This means I would once again have to create an interpreter program in order to parse this data for the important information. This combined with the previous issues would have lead to this program requiring an ever increasing number of moving parts. This would undoubtable lead to bugs needing to be fixed along with an ever increasing time sink. 

## Conclusion

In conclusion, one of the three goals was achieved for this sprint. I feel as though this is, while disappointing, a valuable lesson in scope and prior research as well as time management. Initially this project seemed well within a reasonable scope range for this semester but due to my lack of prior research, turned out to be much larger an undertaking that initially expected. This was something I realized too late to compensate for leading to the current situation. Looking back, had I done some more research, or started on the project a bit sooner, I may have been able to reevaluate the requirements and change direction before it was too late. However, considering the issues I ran into I think this has been a very enlightening experience.

At the end of the day there is little reason for this kind of automation when using the GUI is already so easy and streamlined. Any attempts to go further in this project are therefore unnecessary and would still face problems.

  