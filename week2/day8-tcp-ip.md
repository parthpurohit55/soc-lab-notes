# Day 8: TCP/IP and ports

## Concepts
- IP address: identifies a device on a network
- Port: identifies a service on that device
- Connection: source IP, source port, destination IP, destination port
- TCP three-way handshake: SYN, SYN-ACK, ACK
- RST: sent when nothing is listening on the requested port

## Lab results
- ss -tln: listed the DNS listeners on port 53
- ss -tn: (remote port and purpose for two or three connections)
- Test server on port 8080: LISTEN confirmed, nc succeeded
- Port 9999 with nothing listening: connection refused
