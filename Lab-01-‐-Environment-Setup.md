_**Message for professor:** If I have done this tech journal formatting incorrectly, please let me know so I can do it properly the next time. I know we have submission guidelines but I was unable to find anything for tech journal guidelines as the document listed is private._

**Terms**
* Gateway - This is what separates the LAN from the WAN, all traffic from the LAN is routed through the gateway, which has an address for the LAN, and for the WAN. Example: Network 10.0.1.0 is the LAN, network 10.0.2.0 is the WAN, the gateway would allow traffic to go through the 10.0.1.0 address go to 10.0.2.0. Because the 10.0.1.0 network is separated from the other, the 10.0.1.0 network can have IP addresses that are internal, meaning other networks can have the same IPs as long as they are on a different network.
* WAN - WANs, or Wide Area Networks, are networks that span a larger area than a local network and typically consist of multiple LANs put together, examples of this include the WAN on this assignment which takes everyone in the class' networks and puts them into one collective network, 10.0.17.0.
* DNS - Domain Name Service, is a way of assigning domain names to specific IP addresses on the Internet. This is done so that IP addresses, which are strings of numbers and hard to remember, are avoided to make usage by human users far more easier. This is done by translating the IP into a domain name, such as champlain.edu, and then allowing the user to type the domain name instead of the IP address.

**Tips and Tricks**
* Make sure to keep any device that is connected goes through the LAN to exit the network and enter the WAN.
* To access the shell to ping, utilize the 8 key instead of the 7 key, this makes it a bit more familiar to other OSes (OSs?).
* Access the Control Panel to add new users in Windows.

**Questions**
* How does a firewall work and operate and how to configure it properly?
* Why refer a DNS server to another DNS server instead of setting up the client with the DNS server (i.e. choosing 8.8.8.8 over 10.0.5.2?)
* What is the difference between Windows Server and Windows standard?

**Notes**
* In tracert, using "-h" after tracert followed by a number allows you to limit the hops taken
* Similarly, using "ping" "-n" limits the amount of pings sent.