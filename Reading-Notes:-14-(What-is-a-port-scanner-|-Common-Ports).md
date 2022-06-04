## "What is a Port Scanner and How Does it Work?"

### Summary 
A port scanner is a program that checks network ports for one of three possible statuses – open, closed, or filtered.  
It is a valuable tool in diagnosing network and connectivity issues. 
Can be used by attackers as well. 
A port scanner sends a network request to connect to a specific TCP or UDP port on a computer and records the response. 
A port is a virtual location where networking communication starts and ends. 
A port scanner sends a TCP or UDP network packet and asks the port about their current status--there are 3 types of responses 
1. Open, Accepted: computer responds and asks if there is anything it can do for you
2. Closed, Not Listening: port is currently in use and unavailable at this time
3. Filtered, Dropped, Blocked: computer doesn’t even bother to respond.  

***

Different port scanning techniques:
* Ping--Simplest scan
* TCP Half-open--Referred to as the syn scan 
* TCP Connect--same as the TCP Half-Open scan, but instead of leaving the target hanging
* UDP--slower than TCP scans, work best when you send a specific payload to the target.

***

Difference between TCP and UDP
* TCP: Transmission Control Protocol (TCP) is a nice orderly transaction protocol: TCP sends each packet in order, complete with error checking, verification, and a 3-way handshake to confirm each packet is successful. 
* UDP: UDP doesn’t have any error checking but tends to be faster and UDP is a connectionless protocol.  

***

There are additional port scanning techniques: 
"TCP ACK scan: to map firewall rulesets
TCP Window scan: can differentiate open ports from closed ports but only works on a minority of systems
–scanflags: for the advanced user that wants to send their custom TCP flags in a scan, you can do that in Nmap". 

***

### New vocab
No new vocab

***

### Why this reading matters in relation to topics covered in lecture this week
We used nmap to scan ports on our network for our final lab. This would have been more helpful to read prior to completing the lab. However, it was informative nonetheless. 

***

### Sources cited
[What is a port scanner hows does it work--article--](https://www.varonis.com/blog/port-scanning-techniques)

The assigned Professor Messer video covered all of the main ports that we will come across in networking. He gives brief details regarding each.

[Professor Messer video on ports](https://www.professormesser.com/network-plus/n10-008/n10-008-video/common-ports-n10-008/)
