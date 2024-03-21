# Why Routing is so important and how it relates with the subject I am studying.

Routing is a critical proccess in understanding the first steps in Cybersecurity. By doing this, we can fully understand how machines CAN and SHOULD communicate with one another.
Giving or taking permissions to access certain data on other networks can be very useffull on private networks or public networks.

## Readings: Routing

### Which network mode in VirtualBox can be used to emulate unplugging the Ethernet cable from the network?

There are several network modes in Virtual Box, bute the mode used to emulate unplugging the Ethernet cable from the network is the one VB calls "No attached". A virtual network is installed in a Virtual MAchine (VM), but the network connection is missing. We can also use oany other network mode without ticking the 'Cable Connect' checkbox.

### Which network mode would be best if you wanted to run a server on a VM that could be fully accessible from your physical local area network?

The best network mode  I wanted to run a server ona a VM that could be fully accessible from tour physical local area network is what we call Bridge Adapter Network. This network mode can be used to run servers on VM's tht must be fullt accessible from a physical area network. wHen using the bridged network mode on VB, you can access a a host machine, host of the physical network and external networks.

### What are the three options of promiscuous mode and what does each do?

The promiscuous mode network allows a network adapter to pass all received traffic, no matter to wich adapter the traffic is addressed.

There are **3** options of using the promiscuous mode.

1. Deny. Option set by default. Any traffic that is not intended to the virutal network adapter of the VM is hidden from the VM.
2. Allow VM's. All traffic is hidden from the VM network adapter except the traffic transmitted to and from other VM's.
3. Allow All. A VM network adapter can see all the incoming and outgoing traffic, since there are no restictions in this mode.

### What is Port Forwarding?

Port forwarding, sometimes called port mapping, allows computers or services in private networks to connect over the internet with other public or private computers or services.
Port forwarding achieves by creating an association called a map between a router’s public, wide area network (WAN) Internet protocol (IP) address and a private, local area network (LAN) IP address for a device on that private network.

Resources:
https://learn.g2.com/port-forwarding
https://www.nakivo.com/

## Things I want to know more about

I want to know not More, but MUCH MORE about routing, mainly about Network Modes so then understand its application on several situations, such as Virtual Box, performing connections with the host and its Virtual Machines.