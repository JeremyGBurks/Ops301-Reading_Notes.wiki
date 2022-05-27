## "How to capture network traffic ? SPAN vs TAP"

### Summary 
How to capture network traffic: SPAN. 
Port mirroring (also known as SPAN or roving analysis): "a method of monitoring network traffic which forwards a copy of each incoming and/or outgoing packet from one (or several) port(s) (or VLAN) of a switch to another port where the analysis device is connected."  
How to configure:n an admin selects one or more ports from which all packets will be copied and another port where the copies of the packets will be sent---source to destination.  
It is used as a solution for capturing traffic because it is inexpensive and flexible. 

***

![](https://www.pcwdld.com/wp-content/uploads/port-mirroring-explanation-and-howto-tutorial-and-lab-730x480.jpg)

***

Drawbacks to port mirroring:
* Consumes significant CPU resources while active. 
* There is a risk of not receiving some packets. 
* If there is traffic congestion at the switch level, port mirroring is likely to drop some traffic. 
* A better solution for long-term monitoring may be a passive TAP or an Ethernet repeater. 

***

Advantages of port mirroring:
* Low cost
* Can be configured remotely through IP or Console port
* It's the only way to capture intra-switch traffic
* A good way to capture traffic on several ports at once

***

(More) Drawbacks of port mirroring:
* Isn't adequate for fully utilized full-duplex links
* Filters out physical errors 
* The impact on the switch's CPU
* It can alter the timing of the frame
* SPAN has a lesser priority than port to port data transfer
 
***

![](https://support.alertlogic.com/hc/article_attachments/360063414891/mceclip0.png)

***
How to capture network traffic: TAP (terminal access point). 
* A TAP is a hardware device which can passively capture traffic on a network.
* It is commonly used to monitor the traffic between two points in the network. 
* The network TAP has at least three ports: an A port, a B port, and a monitor port.  
* "used in security applications because they are non-obtrusive, are not detectable on the network, can deal with full-duplex and non-shared networks, and will usually pass-through traffic even if the tap stops working or loses power."  

***

Advantages of TAP:
* No risk of dropped packets
* Monitoring of all packets 
* Full visibility, including congestion situations

***

Drawbacks of TAP: 
* May require two listening interfaces on the analysis device
* Costly 
* No visibility on intra-switch traffic
* Not appropriate for the observation of a narrow traffic range

***

### New Vocab
No new vocab introduced in this reading 

***

### Why this reading matters in relation to topics covered in class
We are getting into more cybersecurity networking concepts as we edge closer to the end of 301. The next lab has us doing port mirroring.

***

### Sources Cited
[How to capture network traffic--article--](https://accedian.com/blog/capture-network-traffic-span-vs-tap/)