#Read: Class 02

## What is a port? Describe it with an analogy that would help a family member understand.

A port can be compared to a physical port, where we have several docks for ships to dock, it is up to us as cybersecurity professionals to manage these docks to let or not dock ships with information

## What does a port scanner send to a port to check the current status?

Port scanning is a method of determining which ports on a network are open and could be receiving or sending data. It is also a process for sending packets to specific ports on a host and analyzing responses to identify vulnerabilities.

## When a port scanner sends a request to connect, what are the three possible responses? Describe them.

The three possible responses are: Opens POrts, CLosed Ports and Filtered Ports

Port scanning is a critical aspect of cybersecurity, enabling both attackers and defenders to assess the security posture of a network. **Open ports** serve as potential entry points for attackers, highlighting areas of vulnerability that need to be addressed. **Closed ports** indicate a degree of security but still require monitoring to prevent potential exploitation. **Filtered ports**, typically blocked by firewalls, represent proactive defense mechanisms that actively thwart unauthorized access attempts.

## What is the difference between TCP and UDP?

**UDP** scans are slower than **TCP** scans, but there are plenty of exploitable UDP services that attackers can use, DNS exfiltration, for example. Defenders need to protect their UDP ports with the same voracity as their TCP ports.

They differ in their approach to data transmission and reliability.

Connection-Oriented vs. Connectionless:

**TCP** is connection-oriented, ensuring reliable, ordered delivery of data through established connections.
**UDP** is connectionless, providing faster transmission without guarantees on delivery order or reliability.
Reliability and Error Handling:

**TCP** guarantees reliable delivery and includes mechanisms for error detection, retransmission, and flow control.
**UDP** does not ensure reliability or error handling, leaving it to the application layer to manage if necessary.
Header Overhead:

**TCP** headers include additional information for connection management, leading to higher overhead.
**UDP** headers are minimal, making it lightweight and efficient for certain applications.
Usage:

**TCP** is ideal for applications requiring reliable, ordered delivery, such as web browsing, email, and file transfer.
**UDP** is favored for real-time applications like streaming media, online gaming, VoIP, and DNS, where speed is prioritized over reliability.

## List and describe the ports used for the following

Here's a list of commonly used ports for various protocols along with brief descriptions of each:

**Telnet:**

Port Number: 23 (TCP)
Description: Telnet is a network protocol used for remote access to devices. It provides terminal emulation over a network connection, allowing users to remotely log in to servers, routers, switches, etc.

**SSH (Secure Shell):**

Port Number: 22 (TCP)
Description: SSH is a secure network protocol used for secure remote access, secure file transfer, and secure tunneling. It provides encrypted communication between two networked devices.

**DNS (Domain Name System):**

Port Number: 53 (TCP and UDP)
Description: DNS is a hierarchical decentralized naming system for computers, services, or other resources connected to the Internet or a private network. It translates domain names to IP addresses and vice versa.

**SMTP (Simple Mail Transfer Protocol):**

Port Number: 25 (TCP)
Description: SMTP is a protocol used for sending email messages between servers. It handles the outgoing mail delivery process from a sender's mail server to a recipient's mail server.

**HTTP (Hypertext Transfer Protocol):**

Port Number: 80 (TCP)
Description: HTTP is the foundation of data communication on the World Wide Web. It defines how messages are formatted and transmitted, and how web servers respond to requests from web clients.

**HTTPS (Hypertext Transfer Protocol Secure):**

Port Number: 443 (TCP)
Description: HTTPS is the secure version of HTTP, encrypted with SSL/TLS. It ensures secure communication over the internet by encrypting data sent between the client and the server.

**RDP (Remote Desktop Protocol):**

Port Number: 3389 (TCP)
Description: RDP is a proprietary protocol developed by Microsoft for remote access to Windows-based systems. It allows users to connect to and control a remote computer over a network connection.

**Ping:**

ICMP (Internet Control Message Protocol)
Description: Ping does not use specific ports like other protocols. Instead, it uses ICMP echo requests and replies to test the reachability of a host on an Internet Protocol (IP) network. However, some firewalls may block ICMP traffic.