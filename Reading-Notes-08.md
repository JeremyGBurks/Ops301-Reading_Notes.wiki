## "VirtualBox Network Settings: Complete Guide"

### Summary
Each VM can have up to eight virtual network adapter each are referred to as a network interface controller (NIC). 
There are six virtual adapter types that can be virtualized by VirtualBox:  
1. AMD PCnet-PCI II (Am79C970A)
2. AMD PCnet-FAST III (Am79C973)
3. Intel PRO/1000 MT Desktop (82540EM)
4. Intel PRO/1000 T Server (82543GC)
5. Intel PRO/1000 MT Server (82545EM)
6. Paravirtualized Network Adapter (virtio-net)

***

VirtualBox provides limited support for jumbo frames (Ethernet frames that can carry packets which size is more than 1,500 bytes). 

***

### VBox Network modes:
* Not attached: "A virtual network adapter is installed in a VM, but the network connection is missing, much like when you unplug the Ethernet network cable when using a physical network adapter."  
* NAT: Enabled by VMs by default. "A guest operating system on a VM can access hosts in a physical local area network (LAN) by using a virtual NAT (Network Address Translation) device...This default network mode is sufficient for users who wish to use a VM just for internet access."  The default address of the virtual DHCP server used in the NAT mode is 10.0.2.2 (this is also the IP address of the default gateway for a VM). The network mask is 255.255.255.0. 
* NAT Network: Similar to NAT mode used when configuring a router. With NAT Network, multiple virtual machines can communicate with each other via the network. They can access hosts in the physical network and can access external networks including the internet.  
The default address of the NatNetwork is 10.0.2.0/24. 
The default gateway IP is 10.0.2.1. 
* Bridged Adapter: "This mode is used for connecting the virtual network adapter of a VM to a physical network to which a physical network adapter of the VirtualBox host machine is connected...the IP address of a VM virtual network adapter can belong to the same network as the IP address of the physical network adapter of the host machine when the bridged mode is used."  
Promiscuous mode allows a network adapter to pass all received traffic, no matter to which adapter the traffic is addressed.  
* Internal Network: "VMs connected to this network can communicate with each other, but they cannot communicate with a VirtualBox host machine, or with any other hosts in a physical network or in external networks."  
* Host Only: "This network mode is used for communicating between a host and guests. A VM can communicate with other VMs connected to the host-only network, and with the host machine. The VirtualBox host machine can access all VMs connected to the host-only network.
* Generic Driver: allows you to share the generic network interface. "Two sub-modes are available for VirtualBox Generic Driver mode – UDP Tunnel and VDE (Virtual Distributed Ethernet) Networking."  
![](https://www.nakivo.com/blog/wp-content/uploads/2019/07/VirtualBox-network-settings-%E2%80%93-Comparison-of-VirtualBox-Network-Modes.webp)

***

### Port Forwarding
This is a process of intercepting traffic addressed to the appropriate IP address and port in addition to redirecting that traffic to a different IP address and/or port. Typically used for providing access to particular network services that are hidden behind the NAT from external networks.

***

### New Vocab
No new vocab introduced in this reading

***

### Why this reading matters in relation to topics covered in class
This reading is important due to many of the labs we are completing are utilizing different VBox "Network Modes". This reading was especially helpful in understanding Host Only mode and Port Forwarding. 

***

### Sources cited
[Virtualbox Network Settings--Article--](https://www.nakivo.com/blog/virtualbox-network-setting-guide/)