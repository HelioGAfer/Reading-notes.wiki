Read: Class 01	
OSI MODEL

1.	OSI stands for Open Systems Interconnection.


2.	Physical Layer – Layer 1
The physical layer contains information in the form of bits. It is responsible for transmitting individual bits from one node to the next.

Data Link Layer – Layer 2
The main function of this layer is to make sure data transfer is error-free from one node to another, over the physical layer. When a packet arrives in a network, it is the responsibility of the DLL to transmit it to the Host using its MAC address.

Network Layer – Layer 3
The network layer works for the transmission of data from one host to the other located in different networks. It also takes care of packet routing and selection of the shortest path to transmit the packet, from the number of routes available. The sender & receiver’s IP addresses are placed in the header by the network layer. 

Transport Layer – Layer 4
The transport layer provides services to the application layer and takes services from the network layer. The data in the transport layer is referred to as Segments. It is responsible for the end-to-end delivery of the complete message.

Session Layer – Layer 5
This layer is responsible for the establishment of connection, maintenance of sessions, and authentication, and also ensures security.

Presentation Layer – Layer 6
The presentation layer is also called the Translation layer. The data from the application layer is extracted here and manipulated as per the required format to transmit over the network. 

Application Layer – Layer 7
Implemented by the network applications. These applications produce the data, which has to be transferred over the network. This layer also serves as a window for the application services to access the network and for displaying the received information to the user. 


3.	The “Hardware layers” are:
- Physical
- Data Link
- Network

The “Software layers” are:
- Session
- Presentation
- Application

The Layer 4 – Transport Layer is often considered neither hardware layer nor software layer.

This means that the hardware layers work on a more physical level, such as Hub, repeaters,Modems, cables, switch, bridge and routers.

On the other hand, the software layers work on a more logical perception, like gateways , image files, applications.

4.	Using OSI model as a framework for troubleshooting, you can systematically approach network issues, identify potential causes, and implement targeted solutions to resolve them effectively.

- Identify Layer: Determine which layer of the OSI model the issue likely resides in.
- Narrow Down: Focus on the specific problem within that layer.
- Use Layer-Specific Tools: Employ appropriate tools for each layer to diagnose the problem.
- Follow Data Flow: Trace the data flow through layers to pinpoint the issue.
- Isolate and Test: Isolate suspected components and perform tests to confirm the cause.
- Document and Learn: Keep records of troubleshooting steps and outcomes for future reference and learning.


Wireshark

1.	Wireshark is a open source network analyzer that can capture and display real-time details of network traffic. It is particulary useful for troubleshooting network issues , analyzing network protocols and ensuring network security. Networks must be monitored to ensure smooth operations and security.

2.	A data packet is a unit of data made into a single package that travels along a given network path. Data packets are used in Internet Protocol (IP) transmissions for data that navigates the Web, and in other kinds of networks.

3.	Three high-level things that Wireshark can accomplish are

1 - Packet Capture
2 – Filtering and;
3 – Visualization

However , this features can used for bad , nefarious use but also for good, benevolent intentions.

On the Packet Capture its can be used for:

Nefarious Use - Use Wireshark to intercept and analyze network traffic, capturing sensitive information like login credentials, financial data, or personal information exchanged over unencrypted protocols. 

Benevolent Use - Use Wireshark to monitor network activity, detecting unauthorized access atentas, and identifying potential security threats.

On the Filtering level:

Nefarious Use - Attackers utilize Wireshark to dissect network protocols, identifying weaknesses to explore or launch sophisticated attacks such as Denial of Service (DoS) or Man-in-the-Middle (MitM).

Benevolent Use - Malicious users employ packet filtering to target specific traffic, capturing packets containing sensitive data or evading detection by security tools.

On the Visualization level:

Nefarious use - Malicious users employ packet filtering to target specific traffic, capturing packets containing sensitive data or evading detection by security tools.

Benevolent use - Apply packet filtering to streamline capture operations, focusing on relevant traffic for analysis.

