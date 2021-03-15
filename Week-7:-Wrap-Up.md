Deliverable Statement:

This sprint was focused on the initial goal of implementing a solution for session bypass for trusted high bandwidth connection that occur during downloads or file transfers or similar. This was achieved to a limited degree using snort ids and its built in features. Moving forward I would like to create some kind of way to automatically add trusted IPs dynamically to the list of trusted connections, or at least streamline the process so users don't have to go through the longer process that snort has by default to add these connections.

# Initial Goals:

* Determine and choose an OS to use for session bypass

* Implement basic session bypass

* Customize to allow or dynamic updates or streamlined updates to trusted IPs/ connections.

# Progress:

## Determine OS

This choice ended up being between two big OSs and those were pfsense or VyoS, For this part of the project I decided to go with pfsense as an IDS was needed to start this project, and I knew snort was available through pfsense. This made starting out and getting the groundwork much easier as well as allowing for some more in-depth customization as snort is an open-source IDS.

## Implement basic functionality for bypass:

As stated earlier, I was able to implement snort as an IDS. This was step one in creating a basic session bypass as snort also has basic tools for doing so.

[Snort IDS Install](https://github.com/Benjamin-Whitcomb/Capstone/wiki/Snort-IDS-install)

## Customize to allow or dynamic updates or streamlined updates to trusted IPs/ connections.

going forward I would like to explore a few more features of snort as well as trying to possibly write some kind of script or external tool to update these pass lists when needed. For now, I didn't have time to go any further as many of the ideas I had prior to working with snort failed and made no substantial progress. 



