## "CIDR Block Notation Explained in 2 Minutes"

### Summary
* CIDR notation is a way of representing a CIDR block
* A CIDR block is a range of IP addresses. 
* when creating a network you want to have enough IP addresses without making the CIDR block too large/wasteful. 
* IPv4 is represented by 8 bit decimals or octets separated by periods (127.0.0.1---local host address). 
* 8 bit # in decimal system versus binary has a range between 0-255. 
* Four octets add up to 32 bits with a range of 0.0.0.0-255.255.255.255 (IN CIDR notation this would be 0.0.0.0/0)
* The final digit after the "/" tells us how many bits make up the mask. 
* If you have a CIDR block of 10.0.0.0/16 you are using half of the available bits for the mask (32x.5=16). Masking is left aligned this gives us the range 10.0.0.0–10.0.255.255. The first 2 octets add up to 16 bits and are masked so they don't change. This CIDR block gives us 65,536 (or 2¹⁶) IP addresses. 
* The larger the mask, the smaller the range. 
* "10.0.0.0/24 will give us a range of 10.0.0.0–10.0.0.255, which is just 256 (or 2⁸) IP addresses."

***

### New Vocab
CIDR: "CIDR (Classless Inter-Domain Routing) -- also known as supernetting -- is a method of assigning Internet Protocol (IP) addresses that improves the efficiency of address distribution and replaces the previous system based on Class A, Class B and Class C networks."

***

### Why this reading matters in relation to topics covered in class
This reading likely ties into the lab 9 that we are working on this Saturday with network segmentation. All of this information is important to understand what we are doing within these labs.

***

### Sources cited:
[CIDR Notation explained--Article--](https://medium.com/@ethicalentrepreneur/cidr-block-notation-explained-in-2-minutes-1010ec0dbc15) 
[Definition of CIDR](https://www.techtarget.com/searchnetworking/definition/CIDR#:~:text=CIDR%20(Classless%20Inter%2DDomain%20Routing)%20%2D%2D%20also%20known%20as,B%20and%20Class%20C%20networks.)

***
## "What Is Network Segmentation and Why It Matters?"

### Summary
* Network segmentation is when different parts of a computer network, or network zones, are separated by devices like bridges, switches and routers. 

***

* Benefits of Net Segmentation: 
1. Limiting access privileges to those who truly need it
2. Protecting the network from widespread cyberattacks
3. Boosting network performance by reducing the number of users in specific zones

***

* Types of Network zones to establish:
1. Users
2. Screen subnet
3. Guest network
4. IT workstations
5. Servers by department
6. VOIP/Communications
7. Traditional physical security
8. Industrial control systems
9. Customer databases
* "Everyone running internal systems, whether physical or virtualized, to meet business needs network security."
* "The more complicated the architecture, the more important the need for segmentation"

***

### New Vocab
SDN-powered architecture: "The SDN architecture allows an SDN controller to manage a wide range of data plane resources. A number of different data planes exist; SDN offers the potential to unify and simplify the configuration of this diverse set of resources"

***

### Why this reading matters in relation to topics covered in class
I imagine we are going to be utilizing net sementing in the upcoming lab. This all ties in with the routing module.
***

### Sources cited:
[Network Segmentation--Article--](https://www.comptia.org/blog/security-awareness-training-network-segmentation)

[SDN Architecture--Article--](https://opennetworking.org/wp-content/uploads/2013/02/TR_SDN_ARCH_1.0_06062014.pdf) 