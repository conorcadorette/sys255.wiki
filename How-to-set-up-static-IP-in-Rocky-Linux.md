1. Enter in your username and password.
* You must enter in your username and password to enter into the system at first.
2. Elevate to root user
* Next, you must utilize the "sudo su" command to elevate yourself to administrative permissions. This will not work if the user isn't a "sudoer", ensure that you are logged into a user account that can elevate itself in order for this to work.
3. Enter into the nmtui application
* The user must then enter in "nmtui" into their command line. This opens up into the nmtui application which allows for a graphic interface (albeit one that is a bit archaic) to ease the usage of entering a static IP into a command-line Linux kernel.
4. Select "Edit a connection" 
* Select the "edit a connection" option and then once on the next screen, select the network adapter which needs to be changed.
5. Access IPv4 configuration
* Tab over until you reach the IPv4 configuration area, then click enter on the first argument (default is set to Automatic), change this to "Manual". Then go the second argument and click "Show"
6. Configure addresses
* Enter in the IP address and CIDR notation for the subnet mask in the first line labelled "Addresses", next you must set the IP in "Gateway" to the default gateway's IP, next you set the DNS server to the DNS server's IP. Tab to search domains and enter in the domain for this server.
7. Save and leave
* Tab to the "OK" in the bottom right corner, tab to the "Back" in the bottom right corner, and then click "Quit". This should now be configured with Static IP.
