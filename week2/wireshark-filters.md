# Day 10: Wireshark filters

## Setup
- Installed Wireshark on Windows, with Npcap for packet capture
- Captured browsing traffic on my own network adapter (Wi-Fi or Ethernet)
- Browsed several sites and ran one search, then stopped the capture

## Filters

### dns
- Shows DNS queries (questions) and responses (answers)
- What I saw: [name lookups, e.g. the domain I visited and its IP answer]
- Why it matters: DNS is often the first sign of what a device is contacting, and it's used for data theft through tunnelling

### tcp.port == 443
- Shows HTTPS traffic, which is encrypted
- What I saw: [number of packets, and the server IPs]
- Why it matters: I can see which servers were contacted, but not the page content, because it's encrypted

### http
- Shows unencrypted web traffic
- What I saw: [few or no results, since most sites now use HTTPS]
- Why it matters: plain HTTP can expose credentials and content, which is why analysts flag it

### ip.addr == X
- Shows all traffic to or from one IP address
- Filter used: [the address, e.g. an IP from your DNS results]
- What I saw: [packet count and the protocol used]
- Why it matters: it follows one conversation from start to finish

### tcp.flags.syn == 1 && tcp.flags.ack == 0
- Shows connection attempts (the first SYN packet of the three-way handshake)
- What I saw: [number of attempts, and the destination ports]
- Why it matters: a burst of these to many ports is a sign of a port scan

## What I noticed
1. [One observation, such as the most common protocol in the capture]
2. [One observation, such as a service that talked to many servers]
3. [One observation, such as a DNS query for a domain I didn't expect, or "nothing unusual"]
