## "Network Address Translation (NAT)"

### Summary
* NAT allows multiple devices to access the internet with a single public IP address.
* "Network Address Translation (NAT) is a process in which one or more local IP address is translated into one or more Global IP address and vice versa in order to provide Internet access to the local hosts." 
* NAT operates on a router or firewall
* Border router is configured with NAT
* "If NAT runs out of addresses, i.e., no address is left in the pool configured then the packets will be dropped and an Internet Control Message Protocol (ICMP) host unreachable packet to the destination is sent."

***

* Inside local add: assigned to the host on the inside (private IP address)
* Inside global add: represents one or more inside local IP addresses to the outside world (inside host as seen from the outside network)
* Outside local add: IP address of the destination host in the local network after translation
* Outside global add: outside host as seen from the outside network (IP address of the outside destination host before translation)

***

* Three ways to configure NAT
1. Static: "a single unregistered (Private) IP address is mapped with a legally registered (Public) IP address i.e one-to-one mapping between local and global addresses". 
2. Dynamic: "an unregistered IP address is translated into a registered (Public) IP address from a pool of public IP addresses."
3. Port Address Translation (PAT) or NAT overload: "many local (private) IP addresses can be translated to a single registered IP address.  Port numbers are used to distinguish the traffic i.e., which traffic belongs to which IP address."

***

* Advantages of NAT:
1. NAT conserves legally registered IP addresses. 
2. It provides privacy as the device’s IP address, sending and receiving the traffic, will be hidden. 
3. Eliminates address renumbering when a network evolves. 

***

* Disadvantages of NAT:
1. Translation results in switching path delays. 
2. Certain applications will not function while NAT is enabled.  
3. Complicates tunneling protocols such as IPsec. 
4. The router being a network layer device, should not tamper with port numbers(transport layer) but it has to do so because of NAT. 

***

### New Vocab
No new vocab introduced in this reading

***

### Why this reading matters in relation to topics covered in class
This reading directly ties into the lab assignment on 05/21. This reading and the accompanying videos helped give more information on NATs function and purpose. 

***

### Sources Cited
[NAT-article-](https://www.geeksforgeeks.org/network-address-translation-nat/)