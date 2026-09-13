_**Message for professor:** As you still haven't graded the first or second assignments, I'm still unaware if I have done this tech journal formatting correctly, please let me know so I can do it properly the next time._

**Terms**
* SSH - Secure Shell, this is a secure way of accessing other devices for operating services securely over networks that aren't secure. While previously other applications were needed to access this, it has been integrated into Windows as of Windows 10.
* nmtui - Linux-based utility which allows for graphical configuration changes to the networking components of a device that otherwise exclusively supports command line. 
* DHCP - DHCP, Dynamic Host Configuration Protocol, is a protocol which allows for IP addresses to be assigned to various devices across the network automatically (i.e. dynamically). This is what the dhcp01-conor server is meant to do in this virtual network environment.
* man command (Linux) - This command allows you to see the manuals within Linux for specific commands. For example, "man ping" will allow you to see the purposes and necessary arguments to make a ping command work within the Linux kernel.

**Tips and Tricks**
* When using the nmtui tool, ensure that you are entering in the IP address and then a CIDR notation (i.e. 192.168.1.1/24). This is because nmtui uses CIDR to denote a subnet mask.
* In lieu of using "su root" or logging in as root to start, always use the "sudo su" command, this allows you to access root without having to enter the root password via elevating your personal account.
* Commands in Linux are different but typically have similar roots to the commands within Windows and as such, if you don't know the command in Linux, use the Windows command and pray. (If it doesn't work you can DuckDuckGo the command).

**Questions**
* If we have exclusively static IP addresses, why are we setting up a DHCP server for that requires computers to be assigned dynamic IP addresses?
* I'm almost certain that a built-in Windows SSH is probably worse than something like PuTTY if it's still being used, in that case, what are some advantages to PuTTY barring familiarity?
* I know about the help command in Windows but it isn't as extensive as Linux's man command. Why is this the case?

**Neat commands**
* cat - The cat command (short for conCATenate) is used to view and modify file contents within the Linux terminal. This is useful for creating new files and combining two preexisting files into one singular file.
* echo - This command is effectively a print command which repeats whatever you say to it back to you in the terminal. For example, if you type "echo Linux", the terminal would respond "Linux".
* tail - This command displays the final part of the file, usually 10 lines. This can be used to look at recent entries on a large document without the need of scrolling all the way down to the bottom. This is especially useful in cases wherein there is no mouse functionality.

**Source for neat commands**
<br />
GeeksforGeeks. “Linux Commands Cheat Sheet.” GeeksforGeeks, 14 July 2023, https://www.geeksforgeeks.org/linux-unix/linux-commands-cheat-sheet/. Accessed 13 Sept. 2026.