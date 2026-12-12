# Day 9: DNS and DHCP

## DNS records
- A: IPv4 address for example.com, TTL 84 seconds
- MX: returned 0 . (no mail server, so email is not accepted)
- TXT: SPF policy "v=spf1 -all" and a verification string

## DNS lookup path
Your device asks the resolver (your DNS server) for a name. The resolver checks its cache first. If it doesn't have the answer, it asks the root servers, then the .com servers, then the domain's own authoritative server. The answer comes back and is stored for its TTL.

## DHCP (DORA)
- Discover: device broadcasts for an address
- Offer: server offers an address
- Request: device accepts the offer
- Acknowledge: server confirms the lease

## Lease
A lease is a temporary permission to use an IP address. The DHCP server gives the device an address for a set time, such as 24 hours. Before the lease runs out, the device asks to renew it. If the device leaves the network or stops renewing, the server takes the address back and gives it to another device. This keeps the pool of addresses from running out.
