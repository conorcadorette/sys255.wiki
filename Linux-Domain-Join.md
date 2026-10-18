One of the most crucial parts of setting up a network is being able to successfully link everything to the domain in order to have one centralized management system. While this is relatively straight forward for Windows devices (assuming Active Directory is the domain management software being used), it may be confusing to understand how to link Linux based services to the domain. It is highly unrealistic to have an entirely Windows-based domain environment and as such it is important to know how to add a Linux server to the domain.

***

**Step 1 - Basic setup**

As with everything, the basic setup begins with trying to access the server. This can be done by either SSHing into the server you are trying to link with local credentials or otherwise accessing the server's command line. This is crucial to ensuring the functionality of this. Once logged into the command line, the user must then elevate to a sudoer in order to perform the next steps.

**Step 2 - Installing necessary packages**

In order to join a Windows based domain, a user must install packages that allow them to establish a connection with the domain controller without being outright rejected. This can be done pretty simply with the command `dnf install realmd samba samba-common oddjob oddjob-mkhomedir sssd adcli -y`. This command installs realmd, samba, oddjob, sssd, and adcli in order to allow for the connection to the server.

**Step 3 - Domain join setup**

Firstly, before anything is done, the date and time of the Linux box should be verified and compared with the date and time of the domain controller. This can be done using the `date` command in Linux. If the dates and times are roughly the same (at most within 5 minutes of each other), then the actual setup steps can begin. The user accessing the Linux box should enter in the command: `realm join --user=(username of domain administrator)@(all capitalized domain name with suffix) (all capitalized domain name with suffix)`. After this, the user will be prompted to enter a password and if everything is successful, the server should be attached to the Active Directory.
`

**Step 4 - Verification**

Just to ensure that everything is fine and dandy, a good domain administrator should verify that Active Directory has actually accepted the server into the domain. This can be done by running the `realm list` command on the Linux server (which is technically a client to the domain controller), and then verifying the existence of the server on the domain controller by checking to see if the device appears in the "Active Directory Users & Computers" application by navigating to the domain and selecting "Computers".