# Week 2: Ports reference

## Concepts
- IP address: identifies a device on a network
- Port: identifies a service on that device
- TCP: reliable, ordered delivery, starts with a three-way handshake (SYN, SYN-ACK, ACK)

## Common ports
- 22 (SSH): encrypted remote login
- 53 (DNS): name to IP lookups
- 80 (HTTP): unencrypted web
- 443 (HTTPS): encrypted web
- 445 (SMB): Windows file sharing, a ransomware target
- 3389 (RDP): Windows remote desktop, a common attack target

## Live connections on my machine
- Remote port 443 (HTTPS): a browser or app connected to a secure website
- Remote port 53 (DNS): a lookup to a DNS resolver for a domain name
- Local port XXXXX: a temporary high port my system used for a reply, for example to my browser

