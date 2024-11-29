## What is Networking 

### A network is simply two or more computers linked together to share data, information or resources. 

## Types of Networks 

### Local Area Network (LAN) 

A LAN network typically spans a single floor or building. This is commonly a limited geographical area. 

### Wide Area Network (WAN) 

WAN networks are long-distance connections between geographically remote networks. 

## Network devices 

### Hubs 

Used to connect multiple devices in a network. 
  * They are less likely to be seen in business or corporate networks than in home networks. 
   * Hubs are wired devices and are not as smart as switches or routers. 

### Switch 

Known as an intelligent hub. Switches are wired devices that know the addresses of the devices connected to them and route traffic to that port/device rather than retransmitting to all devices 

Offering greater efficiency for traffic delivery and improving the overall throughput of data, switches are smarter than hubs but not as smart as routers. Swicthes can also create separate broadcast domains when used to create VLANs. 


### Server 

A sever is a computer that provides information to other computers on a network. Some common servers are: 

* web servers
* email servers
* print servers
* database servers 
* file servers

All of these are, by design, networked and accessed in some way by a client computer. Servers are secured differently than workstations because of the data they contain. 

### Firewall

A firewall is a network device used to filter traffic. Firewalls are essential tools in managing and controlling network traffic and protecting the network. 
* Firewalls are typically deployed between a private network and the internet, but it can also be deployed between departments (segmented networks) or within organizations (overall networks). 
* Firewalls filter traffic based on a defined set of rules, also called filters or access control lists. 

### Router 

Routers are used to control traffic on networks and are also used to connect similar networks and control traffic low between them. 

Routers can be wired or wireless and can connect multiple switches. Smarter than hubs and switches, routers determine the most efficient “route” for the traffic to low across the network. 

### Endpoint

Endpoints are the ends of a network communication link.
* A server 
* desktop workstation 
* tablet
* mobile phone 
* any end user device 

## Other networking terms

### Ethernet 

Ethernet (IEEE 802.3) is a standard that defines wired connections of networked devices. 

* This standard defines the way data is formatted over the wire to ensure disparate devices can communicate over the same cables


### Media Access Control (MAC) Address 

Every network device is assigned a Media Access Control (MAC) address. 
* An example is 00-13-02-1F-58-F5. 
* The first 3 bytes (24 bits) of the address denote the vendor or manufacturer of the physical network interface
* No two devices can have the same MAC address in the same local network; Otherwise, an address conflict occurs

### Internet Protocol (IP) Address 

While MAC addresses are generally assigned in the firmware of the interface, IP
Hosts associate that address with a unique logical address. 
* This logical IP address represents the network interface within the network and can be useful to maintain communications when a physical device is swapped with new hardware. 
* Examples are 192.168.1.1 and 2001:db8::ffff:0:1

## Wi-fi 

### Wireless networking is a popular method of connecting corporate and home systems because of the ease of deployment and relatively low cost

## Network Segmentation 

With a DMZ, host systems that are accessible through the firewall are physically separated from the internal network by means of secured switches or by using an additional firewall to control traffic between the web server and the internal network. Application DMZs (or semi-trusted networks) are frequently used today to limit access to application servers to those networks or systems that have a legitimate need to connect.

![image](https://github.com/user-attachments/assets/0f12f20c-0144-45f5-a47c-3ff9b31a770c)


## Microsegmentation 

Modern cyber attacks take advantage of traditional security models to move easily between systems within a data center. Microsegmentation aids in protecting against these threat. 

### Microsegmentation Characteristics 

* Microsegmentation allows for granular restrictions within the IT environment, to the point where rules can be applied to individual machines and/or users, and these rules can be as detailed and complex as desired. For instance, it can limit which IP addresses can communicate to a given machine, at which time of day, with which credentials, and which services those connections can use.
* Microsegmentation uses logical rules, not physical rules, and does not require additional hardware or manual interaction with the device (that is, the administrator can apply the rules to various machines without having to physically touch each device or the cables connecting it to the networked environment).
* Microsegmentation is the ultimate end state of the defense-in-depth philosophy; no single point of access within the IT environment can lead to broader compromise.
* Microsegmentation is crucial in shared environments, such as the cloud, where more than one customer’s data and functionality might reside on the same device(s), and where third-party personnel (administrators/technicians who work for the cloud provider, not the customer) might have physical access to the devices.
* Microsegmentation allows the organization to limit which business functions, units, offices, or departments can communicate with others, to enforce the concept of least privilege. For instance, the Human Resources office probably has employee data that no other business unit should have access to, such as employee home address, salary, and medical records.
* Microsegmentation, like VLANs, can make HR its own distinct IT enclave, so that sensitive data is not available to other business units, thus reducing the risk of exposure.
* In modern environments, microsegmentation is available because of virtualization and software-defined networking (SDN) technologies. In the cloud, the tools for applying this strategy are often called “virtual private networks (VPN)” or “security groups.”
* Even in your home, microsegmentation can be used to separate computers from smart TVs, air conditioning, and smart appliances, which can be connected and have vulnerabilities.









