# homelab-projects

This repo documents the work I've done on my homelab projects.



### Home Network Security Lab (last updated 12/28)
For my first lab, I set up an OPNSense router on a PC I bought from eBay. I configured 4 VLANs on this network and configured firewall rules to deny traffic between them. I configured AdGuard DNS on the router to filter out ads and other potentially dangerous content, and set up WireGuard to allow for remote management and local network access from any location. Finally, I set up a basic IDS with Suricata that will flag suspicious network requests.

I designed this network with 4 different networks: a VM network that will keep virtual machines separate from other network traffic, a DMZ network for a web server, a main network for my devices, and a guest network to isolate unknown or low trust devices. I set firewall rules to default deny traffic between all subnets except the main subnet.

[ insert network diagram here ]

[ insert firewall rules table here ]

discuss troubleshooting here

discuss testing here

[ insert log screenshot here]
