# homelab-projects

This repo documents the work I've done on my homelab projects.



### Home Network Security Lab (last updated 12/31)
For my first lab, I set up an OPNSense router on a PC I bought from eBay. I configured 4 VLANs on this network and configured firewall rules to deny traffic between them. I configured AdGuard DNS on the router to filter out ads and other potentially dangerous content, and set up WireGuard to allow for remote management and local network access from any location. Finally, I set up a basic IDS with Suricata that will flag suspicious network requests.

I designed this network with 4 different networks: a VM network that will keep virtual machines separate from other network traffic (192.168.20.0/24), a DMZ network for a web server (192.168.30.0/24), a main network for my devices (192.168.10.0/24), and a default guest network to isolate unknown or low trust devices (192.168.0.0/24). I set firewall rules to default deny traffic between all subnets except the main subnet.

#### Firewall Configuration

<img width="2117" height="987" alt="Screenshot 2026-12-31 171442" src="https://github.com/user-attachments/assets/31f13991-e7c9-4f56-8af0-145e1e2444c4" />

Here is a breakdown of the rules shown in this picture:
- The first three rules are set to block all traffic between any of the VLANs that aren't the main one. I have it configured so that I can send traffic from the main VLAN to any other VLAN, but not the other way around. This allows me to interact with my VMs and other separated devices without giving them a path in to my main network.
- I have a rule allowing in external UDP traffic on port 51820 so that my Wireguard VPN has a port to connect to.
- I have a rule allowing my VPN network to communicate with my other networks.

#### Troubleshooting

Most of the setup for this project went smoothly, but I did have a few issues. The first issue I had was setting up the VPN network. I had accidentally set the VPN network range to 192.168.10.0/24, which was already in use by my main network. This prevented the connection from working and confused me for a little while, but when I went back over my settings a second time I spotted it and fixed the configuration.

The other issue I had was getting the VPN network to resolve DNS queries for external sites. I could ping external IP addresses but websites wouldn't load, so I figured the issue must have been with my DNS server. I set the DNS server on my client to 1.1.1.1 to test this theory, and when I did everything worked perfectly. I went back to check my DNS settings and realized that I was pointing to the wrong IP address. I initially was using the default Unbound DNS that comes with OPNSense, but I later switched it to AdGuard DNS to filter out ad traffic and in doing so had switched to a different IP. Once I updated my settings to reflect this, everything worked perfectly.

#### Suricata IDS configuration and testing

I configured Suricata as a basic IDS system to inspect incoming and outgoing packets based on filter lists. I tested it by adding a test rule list that only blocks a specific file download to verify that it was inspecting traffic properly. I have included a screenshot of the log below. This setup is very basic and can only inspect HTTP traffic, so it is not that useful yet and I intend to improve upon this later.

<img width="2085" height="87" alt="Suricata log screenshot" src="https://github.com/user-attachments/assets/7424bec4-07ea-49ff-b2a2-5df49511dfac" />

#### Future Plans

While I am happy with how my first homelab project turned out, I have a couple plans for improving this setup.

- First, I would like to set up a web server with port forwarding in a physically separate DMZ on a different switch. I have another switch to do this with but I have to wait until I am back at college.
- Second, I would like to improve my IDS setup. Suricata can only inspect HTTP traffic, so it is basically useless for anything other than a fun project. In the future I would like to find something more advanced and get that set up.
- Finally, I would like to run some pentesting on my networks and verify that all my firewall rules are working properly. I do not know how to do this yet so I will come back to this once I better understand pentesting tools like nmap.
