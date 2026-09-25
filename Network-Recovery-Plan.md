<img width="844" height="733" alt="image" src="https://github.com/user-attachments/assets/84e08506-c6b9-4d57-b07d-7bdd1b0b56c8" /><br/>
Currently, at least as of the time I am writing this. This is the current view of my network along with all services/names and IPs. This beautiful network will be absolutely tarnished and demolished by the time I begin Tuesday's class and thus I need a plan to repair this.
<br/><br/>

**Starting off**<br/>
Since everything is being burnt to the ground, it is necessary to even do the most basic of tasks. This includes recabling the network to ensure everything is connected, resolving the DNSs via the firewall and then the DNS server.

To do this, I will refer back to the labs completed in class, alongside any notes that I may have taken to see any methods of doing these. Assumedly, the wiring will be the same, just connect the fw01-conor device to the WAN and LAN and everything else exclusively to my LAN, but I've heard that the operating systems may differ slightly which could provide an interesting challenge. I am going to assume (fully aware that this is desperation) that the other functions will be relatively similar in the setup of the devices. Once static IPs are configured for fw01-conor and wks01-conor, which I can do via nmtui, the Unix method, or Windows Control Panel, I will configure the firewall's settings for DNS forwarding, making my server go to Google's 8.8.8.8, using the GUI interface from the workstation's browser. 


**Active Directory**<br/>
Assuming we are using Active Directory still, my next step is to configure everything relating to Active Directory. For this, I'm going to consult the prior labs which focus on components of Active Directory and configure all the users, names, computers, groups, and group policies. I will set up the conor.cadorette, conor.cadorette-adm, alice, bob, and charlie accounts with the proper permissions according to the custom-desktop group and SYS255 OUI. I will also add all the computers to the domain and ensure that I am able to log in with user credentials on the computers which support it. Following the complete setup, I will then confirm that everything is fine and dandy before going on to the next step.

**Finer details**<br/>
After completing this, I will configure DHCP and anything miscellaneous that needs to be configured utilizing the DHCP server. I will do this primarily based upon the DHCP lab and any other nooks and crannies which I missed across any of the other labs. Following this setup, I will also try to change the IP from assigning statically to assigning dynamically on my workstation PC. Following the DHCP setup and any other miscellaneous quirks, I should be all set up.

**Other important things to note**<br>
* I should probably do a test run if I have the time this weekend to ensure that everything is working well with my plan.
* The operating systems may slightly change so I should be prepared for that.
* I should clear Tuesday's schedule for at least 2 hours after class to ensure I can complete this in one sitting.