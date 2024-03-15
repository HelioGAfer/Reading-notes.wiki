# Readings: Network Segmentation

## Reading

### What is CIDR notation? a CIDR block?

**CIDR** (Classless Inter-Domain Routing or supernetting) is a method of assigning IP addresses that improves the efficiency of address distribution and replaces the previous system based on Class A, Class B and Class C networks.
**A CIDR Block**is the ability to group blocks of addresses into a single routing network is the hallmark of CIDR, and the prefix standard used for interpreting IP addresses makes this possible. CIDR blocks share the first part of the bit sequence that comprises the binary representation of the IP address, and blocks are identified using the same decimal-dot CIDR notation system that is used for IPv4 addresses.

## How many octets are found in an IPv4 address?

An IPv4 (version 4 of IP) address is usually represented as four 8-bit decimal numbers or octets separated by dots, for example 127.0.0.1 (localhost on most systems). 

## Setting binary aside and using the decimal system, what is the range of numbers found in an octet?

In 8-bit number when represented in the decimal system as opposed to binary has a range of 0–255 (2^8 = 256).


## What does the final digit after the “/” represent in an IPv4 address?

It indicates the subnet mask of the IP. IP has 32 bits, and number after the slash tells you where does the network part end, host part starts. and /24 says that first 24 bits are used for network designation, while last 8 bits are used for various hosts inside that network.

## How many IP addresses are in the CIDR block 10.0.0.0/24?

As you can see, the larger the mask, the smaller the range. So 10.0.0.0/24 will give us a range of 10.0.0.0–10.0.0.255, which is just 256 (or 2⁸) IP addresses.

## What is Network Segmentation and Why it Matters?

### In your own words, describe network segmentation.

Network Segmentation is the pratice that consists on dividing large networks into smaller ones, in form of devices like switches, routers or firewalls.
### Network segmentation isn’t important as long as the network is using a well configured firewall. Do you agree? Why or why not?

 I think well configured firewalls are, indeed, very important to network segmentation, but it isn't enough,  with time they can become obsolete. We must protect our network with serveral additional layers.

### What is a screened subnet?

A screened subnet firewall is network security architecture that delivers an additional layer to protect against third-party attacks. This security system consists of three interfaces. The first one, the public interface, connects to the internet. The second one, the screened subnet or the demilitarized zone (DMZ), serves as the buffer and separates the internal and external areas. The third interface connects to the internal network. 

### Cameras, ID card scanners, locked doors and biometrics are just a few examples of what type of security?

They should be included on Traditional Physical Security

## Things I Want to know more About

- Types of network segmentation (https://www.comptia.org/blog/security-awareness-training-network-segmentation).
- Screened Subnet Firewall (https://nordvpn.com/pt/cybersecurity/glossary/screened-subnet-firewall/).






Sources:

https://medium.com/
https://www.techtarget.com/
https://whatismyipaddress.com/
https://www.subnet-calculator.com/cidr.php
https://www.comptia.org/
