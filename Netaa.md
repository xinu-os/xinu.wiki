Team Members
============

*(All emails are @mu.edu)*

-   Aaron Gember: aaron.gember, (414) 550-5820
-   Adam Koehler: adam.koehler
-   Brian Smith: brian.smith
-   Cathy Vuong: catherine.vuong
-   Kyle Jackson: kyle.jackson
-   Tim Blattner: timothy.blattner

Team email list: agember-es{at}mscs{dot}mu{dot}edu

Documentation
=============

<Image:Netaa_network_daemons_plan.pdf>

<Image:Netaa_network_send_plan.pdf>

Timeline
========

### Thursday, February 14: Meeting

-   6pm in Cudahy 310

-   Adam, Tim, and Kyle are researching ICMP. Aaron, Brian, and Cathy are researching ARP.
-   Extra shell commands will be assigned at next meeting.

### Monday, February 18: ICMP Subgroup Meeting

-   3:45pm in Cudahy 310
-   Meeting before class to go over questions or concerns on implementation.

### Thursday, February 21: Meeting

-   6pm in Cudahy 310
-   Meeting to ensure progress and to assign the remaining pieces of the project.

### ~~Wednesday, February 27~~ Sunday, March 2: Part 1 Deadline

-   ARP (Address Resolution Protocol) **[completed February 29, 2008]**
    -   ~~send~~ [completed February 28, 2008]
    -   ~~receive~~ [completed February 22, 2008]
    -   ~~receiveDaemon~~ [completed February 27, 2008]
    -   ~~arpTimer - cache timeout~~ [completed February 29, 2008]
    -   ~~shell command (arp)~~ [completed February 28, 2008]

-   ICMP (Internet Control Message Protocol) **[completed February 28, 2008]**
    -   ~~echo request~~ [completed February 22, 2008]
    -   ~~echo reply~~ [completed February 28, 2008]
    -   ~~daemon~~ [completed February 22, 2008]
    -   ~~shell command (ping)~~ [completed February 27, 2008]

-   Shell commands **[completed February 28, 2008]**
    -   ~~snoop (packet sniffer)~~ [completed February 26, 2008]
    -   ~~ethstat~~ [completed February 28, 2008]
    -   ~~guesswho~~ [completed February 23, 2008]

-   Other **[completed February 27, 2008]**
    -   ~~netSend~~ [completed February 26, 2008]
    -   ~~chkSum~~ [completed February 27, 2008]

### Monday, March 3: Project Team Meeting

-   Discuss part two of the project, all team members should read up on all parts of the second stage before the meeting occurs.

### Wednesday, April 2: Part 2 Deadline [completed April 2, 2008]

-   ~~DHCP (Dynamic Host Configuration Protocol)~~ -- Aaron & Cathy [completed April 1, 2008]
    -   [RFC](http://tools.ietf.org/html/rfc2131)
    -   [Wikipedia Page](http://en.wikipedia.org/wiki/Dynamic_Host_Configuration_Protocol)

-   ~~Traceroute~~ -- Adam & Kyle [completed April 2, 2008]
    -   [ICMP Wiki Page](http://en.wikipedia.org/wiki/Internet_Control_Message_Protocol)
    -   [Wikipedia Page](http://en.wikipedia.org/wiki/Traceroute)
    -   ~~Request~~ [completed April 2, 2008]
    -   ~~Reply~~ [completed March 26, 2008]
    -   ~~Shell command~~

-   ~~Rdate -- Tim & Brian~~ [completed April 3, 2008]
    -   [Time Protocol](http://www.faqs.org/rfcs/rfc868.html)
    -   [man page](http://www.linuxcommand.org/man_pages/rdate1.html)

-   ~~UDP~~ -- Aaron & Adam [completed March 28, 2008]
    -   [UDP RFC](http://www.faqs.org/rfcs/rfc768.html)
    -   ~~UDP Daemon~~ [completed March 24, 2008]
    -   ~~UDP ports device~~ [completed March 28, 2008]
    -   ~~Shell command udpstat~~ [completed March 24, 2008]

### Monday, May 5: TCP Deadline

-   Research
    -   [TCP RFC](http://www.faqs.org/rfcs/rfc793.html)
    -   <Image:TCPIP_State_Transition_Diagram.pdf>

### Future Development

-   X11
    -   [Wikipedia](http://en.wikipedia.org/wiki/X11)
    -   [Wikipedia](http://en.wikipedia.org/wiki/X11)
    -   [Other implementation](http://toastytech.com/guis/remotex11.html)
    -   [Book: X Window Programming from Scratch by J. Robert Brown](http://proquest.safaribooksonline.com/0789723727)
    -   [X11 RFC](http://www.faqs.org/rfcs/rfc1013.html)
    -   [X.org](http://www.x.org/wiki/)

Cautions
========

1.  Be aware of critical sections, you may need to disable and restore interrupts.

Known Bugs
==========

1.  Sporadically receive PDE errors, running etherClose seems to fix things.
2.  Memory fragmentation occurs when packets are received and processed.

