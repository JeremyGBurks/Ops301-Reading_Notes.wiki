## "Understanding Network Data Delivery: Layers 2 and 3 of the OSI Model"

### Summary
OSI Model: The Open Systems Interconnection.   
7-layers of OSI model:
* Physical
* Data Link
* Network
* Transport
* Session
* Presentation
* Application

What is layer 2?  
layer 2 is split into two parts: the media access control (MAC) sub layer and the data link sub-layer.  
MAC sub layer: "MAC (or physical) addressing provides an effective method of moving data across a small community of computing devices where routing traffic between multiple communities is not required".  
A MAC address consists of a series of 12 hexadecimal numbers.  
* The first six numbers are useful in identifying the manufacturer of the network interface card
* The last six numbers are assigned by the card manufacturer, providing a unique addressing scheme.  

Data link sub layer: 
Another function is to establish protocols that relate to the structure of data frames that are placed on the network for data transmission.  
Each frame includes the MAC address of the source of the frame and the MAC address of the intended recipient.  

What is layer 3?
Referred to as the networking layer.  
It "provides the structure relating to how data can be efficiently transferred from one network to another". 
With modern networking, we use the TCP/IP suite of protocols.  
Remember that a portion of an IP address is allocated for both network and host identification.

***

#### New Vocab
No new vocab introduced in this reading. 

***

### Why this reading matters in relation to topics introduced this week
This reading directly relates to the entire 301 course as well as our compTIA Net+ exam. This is important information to commit to memory.  

***

### Sources cited
[OSI Model--Article--](https://www.comptia.org/blog/layers-2-and-3-osi-model)


***


## "What Is Wireshark and How Is It Used?"


### Summary
* It's a network protocol analyzer
* It helps you capture network packets and display them at a granular level. 
* Put network traffic under a microscope. 
* Zoom in on the root cause of problems, network analysis and network security.  
* "Wireshark is the most often-used packet sniffer in the world". 

Wireshark does three things:  
1. "Packet Capture: Wireshark listens to a network connection in real time and then grabs entire streams of traffic – quite possibly tens of thousands of packets at a time."  
2. "Filtering: Wireshark is capable of slicing and dicing all of this random live data using filters. By applying a filter, you can obtain just the information you need to see."  
3. "Visualization: Wireshark, like any good packet sniffer, allows you to dive right into the very middle of a network packet. It also allows you to visualize entire conversations and network streams."

Has many uses like troubleshooting networks that have performance issues.  
It is "used by government agencies, educational institutions, corporations, small businesses and nonprofits alike to troubleshoot network issues." 

* Can’t help a user who has little understanding of network protocols.  
* Can’t grab traffic from all of the other systems on the network under normal circumstances. 
* While it can show malformed packets and apply color coding, it doesn’t have actual alerts.  
* Can’t help with decryption with regards to encrypted traffic. 
* Wireshark can’t tell you if a particular IP address it finds in a captured packet is a real one or not. 

Any packet marked in black is considered to reflect some sort of issue. 

***

#### New Vocab
No new vocab was introduced that was not covered in the compTIA Net+ study guide or covered in class.

***

### Why this reading matters in relation to topics introduced this week
We will use Wireshark for the first time to analyze network traffic in this week's lab. We will also be using it throughout the remainder of the program so it is important to understand how this tool works.

***

### Sources cited
[What is wireshark? --article--](https://www.comptia.org/content/articles/what-is-wireshark-and-how-to-use-it)