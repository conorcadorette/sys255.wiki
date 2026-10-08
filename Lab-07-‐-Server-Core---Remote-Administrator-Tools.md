**Terms**
* RSAT - Also called Remote Server Administration Tools, this allows a user to utilize a GUI interface to manage a server remotely instead of having to deal with other methods of access or the command-line. This is important in the cases where a network has command-line servers set up with Windows. This doesn't work for other operating systems such as Linux or Unix however as it is embedded into the proprietary Windows.
* File Server Resource Manager - A service within the Windows Server environment which allows a domain administrator to properly manage and maintain file servers set up utilizing Windows Server.
* Net Shell - This is a command line tool which allows for the configuration of network related items correctly, using the netsh abbreviation. This shouldn't be confused with Secure Shell (SSH) which is a remote access method.
* Server Message Block - A protocol which uses port 445/TCP, this is proprietary to Windows as it was developed by Microsoft with help from IBM, this allows to share files among other things across a network. This is how network drives work within the network that I have set up as the Sales folder utilizes the SMB to transmit the files to the workstation from the file server.

**Tips and Tricks**
* If a feature doesn't appear to be working, unapply it and reapply it. This will reinstall the feature and should allow it to work properly.
* In most cases, the most restrictive permission will apply to a user within a network. This is known as the principle of least privilege and is a major crux of cybersecurity.
* To drive map, a user must select user configuration, preferences, Windows Settings, and then Drive Maps within the Group Policy setup.
* In order to set a specific group to map the drive mapping to, you must navigate a menu first to find the exact location of the group.

**Questions**
* Besides the blazing fast loading speeds, what are the advantages of completely gutting the GUI from a server's operating system?
* What is the difference between a security group and a distribution group?
* Is it possible to use a command line exclusive server to run an entire network (i.e. the Windows Server 2019 image on fs01? 

**Source**
<br>The following source was utilized for learning how to map a drive: Roberts, Matt. “How To Map Network Drives With Group Policy (Complete Guide).” Active Directory Pro, 13 July 2018, https://activedirectorypro.com/map-network-drives-with-group-policy/. Accessed 7 Oct. 2026.