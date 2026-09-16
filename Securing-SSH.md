**How to prevent root logins via SSH in Rocky Linux**
In order to prevent root logins via SSH in Rocky Linux, a user must modify the /etc/ssh/sshd_config file, specifically the value that indicates PermitRootLogin. Change that from whatever it was to the "no" option. Next, the user must restart the SSH client by entering in "systemctl restart sshd" on Rocky Linux systems, this can be "systemctl restart ssh" on other Linux systems however. Following this, it should no longer be possible to log in as root through the SSH tunnel.

**Terms**
* /var/log/btmp - This is a log used exclusively for testing the logins (or unsuccessful logins) on a Linux machine, this tracks nothing besides the users who were logged into Linux.
* journalctl -u sshd - This is the system log for OpenSSH/SSH on the Rocky Linux operating system, it tracks anything to do with SSH in the Linux client.