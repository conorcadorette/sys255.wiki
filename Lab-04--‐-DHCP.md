**Terms**
* Lease time - How long an IP is assigned before it's renewal by the DHCP server.
* Maximum lease time - The absolute maximum lease time that can be assigned regardless of arguments by the PC.
* Default lease time - The basic amount of lease time assigned by the DHCP server.
* .bak - File type within Linux which serves as a clean backup for any file.

**Tips and Tricks**
* When changing the DHCP lease times, make sure to release the IPs assigned via DHCP before renewing, otherwise the renewal will keep the same lease time as determined previously.
* To change lease time on a Linux-based DHCP server, use the "max-lease-time" and "default-lease-time" additions in the dhcpd.conf file located in /etc/dhcp.
* Even though you have snapshots, always prepare a backup file for crucial configuration files just in case.

**Questions**
* I noticed that when I renewed the DHCP IP for Workstation 1, it kept the same max lease time, why is this the case?
* On such a small network, why is DHCP needed if all devices could be configured statically?
* What would occur if the maximum lease time was lower than the default lease time when configuring DHCP?

**DHCP exploration**
* Discover - This the first packet sent and it is sent by the device needing an IP (represented by 0.0.0.0), once it finds a DHCP server (represented by 255.255.255.255), it completes the discovery process.
* Offer - This is the second packet sent and it is sent by the DHCP server (now with it's IP of 10.0.5.3), and is directed to the device needing an IP, it offers an IP from the DHCP list it has and applies it to the device.
* Request - This is the third packet sent and it is sent by the device again, and this is requesting for the IP that was sent in the offer packet to be assigned to the device.
* Acknowledgement (ACK) - This is the final packet which is sent and all it does is it acknowledges the fact that dynamically assigned IP is... well... assigned.