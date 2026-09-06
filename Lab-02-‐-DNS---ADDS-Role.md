_**Message for professor:** As you still haven't graded the first assignment, I'm still unaware if I have done this tech journal formatting incorrectly, please let me know so I can do it properly the next time. I know we have submission guidelines but I was unable to find anything for tech journal guidelines as the document listed is private._

**Terms**
* Active Directory - Microsoft's own domain management service, it allows a singular (or few) computers to be able to set specific rules for a domain and thus allows easier administration. This can also be done to allow certain computers to access certain directories or certain users to log on to multiple domain computers with the same exact permissions (using OneDrive/email logins).
* DNS - Domain Name System, allows an easy to read name such as google.com to be translated into something a computer can understand such as an IPv4 address so that a human doesn't have to remember a bunch of random numbers.
* Domain - An all-in-one database of every single device, user, or other application within an organization's network which allows them to share resources and set certain permissions.
* Loopback address - An address for 127.0.0.1, this loops back to itself hence the name loopback address.

**Tips and Tricks**
* Always ensure to use an internal DNS server whenever possible, this allows you to block off certain websites or only use the websites you approve, making your job considerably easier.
  * This internal DNS server can be based on other frameworks (i.e. Google's 8.8.8.8/8.8.4.4) but should be made to your tastes.
* The Local Server bar in Server Manager provides a similar purpose to some Control Panel functions regarding the basic configuration of a computer, while also allowing for configuration of server elements.
* Always set the primary administrative password on the AD server to something you know and something you know is secure. This will eventually transform into the domain's admin password.

**Questions**
* How can a sysadmin restrict access to other websites if they are utilizing an external DNS server to base their server on?
* I've vaguely heard about Azure previously, and how it goes with Active Directory in many elements. I know it's cloud based however I'm unsure of what Azure truly is, so simply put, what is Azure and how does it relate to Active Directory?
* Why separate the administrative and normal accounts of a user in a domain? (i.e. adm vs non-adm)

**Notes**
* The difference between a local admin and a domain admin is control, the domain admin controls everything on a domain whereas a local admin merely controls their own device.