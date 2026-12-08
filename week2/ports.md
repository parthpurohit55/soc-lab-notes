## Day 7: Review and live connections

### What I reviewed
- Ports 22, 53, 80, 443, 445 and 3389, and what each carries
- TCP three-way handshake: SYN, SYN-ACK, ACK

### Listening TCP ports (ss -tln)
- Port 53 (DNS) on 10.255.255.254: WSL virtual network resolver
- Port 53 (DNS) on 127.0.0.54: local systemd resolver
- Port 53 (DNS) on 127.0.0.53: systemd-resolved stub on the loopback interface
- Assessment: all three are DNS on local or WSL-internal addresses. Nothing is exposed to the wider network.

### Active connections (ss -tn)
- (Run ss -tn and write the remote port and purpose for two or three ESTAB lines)

### Note on Unix and vsock sockets
- The earlier ss output listed Unix sockets (u_str, u_dgr) and vsock connections (v_str). These are local system connections between services, the Windows host and WSL, not network ports, so I focused on TCP for the port analysis.

### Still unsure about
- Whether the vsock connections to port 50000 and 1804419xxx are normal WSL plumbing. I believe they are, but I'll confirm when I next review.
