For many users, setting up a website on their own web server seems to be a daunting task. As such, many indie website designers tend to use externally hosted web server to run their websites off of and many others use drag-and-drop website designing programs such as Google Sites or Wix in order to run their websites. However, this can be insecure as it leaves the web server outside of the domain and thus unable to be protected by your regulations. For someone who would like to have control over their own web server, setting up one with Apache is an effective yet simple method of doing so. This will serve as a guide for doing so.

***

**Step 1 - Basic setup**

As with everything, the basic setup begins with trying to access the web server. This can be done by either SSHing into the server you are trying to link with local credentials or otherwise accessing the web server's command line. This is crucial to ensuring the functionality of this. Once logged into the command line, the user must then elevate to a sudoer in order to perform the next steps.

**Step 2 - Installing necessary packages**

In order to run your own web server, one must initially install the packages that would be necessary to both accessing the web server and also exploiting the full capabilities of said web server. The two most important packages in this instance as the httpd (standing for HTTP daemon), and php packages. These can be installed with the following command for HTTPD: `sudo dnf install -y httpd`, and this command for PHP: `yum install -y php`. This allows the Apache service to be properly setup and the PHP to also work.

**Step 3 - Whitelisting and starting the services**

Next, in order to make sure that the website can be accessed from the outside world, the administrator then needs to allow the http and https through the firewall. This can be done with the following command: `firewall-cmd --add-service=http/https --permanent` with HTTP or HTTPS being case sensitive for lowercase letters. The user then should reload the firewall by entering `firewall-cmd --reload` such that the services are locked in as functional. Next, the user needs to start the httpd service which can be done with the following commands: `systemctl start httpd` in order to start the service and then `systemctl enable httpd` to ensure that it is turned on whenever the web server is turned on.

**Step 4 - Verification**

Following the prior steps, the firewall and Apache functionality can be confirmed rather simply. For the firewall's functionality, a user needs to enter the following command: `firewall-cmd --list-all`. If the firewall configuration from the previous step was successful, you should be able to see the "http" and "https" services listed. Following this, from another box, you need to access the web server through a web browser through either it's IP address or assigned name, if this is successful you should see a website saying "HTTP Server Test Page". This means you have successfully configured Apache and you can now access it.

**OPTIONALish: Step 5 - Personal setup**

In order to make the Apache web server your own, you must first disable the test page by editing the file located at `/etc/nginx/nginx.conf` such that everything on the page is commented out. This ensures you can revive the test page if necessary while also neutralizing the effects. After this, a user must navigate to the `/var/www/html` folder and create a file called "index.html". This will serve as the home page of the website. This step is only necessary if there isn't a pre-existing website or you didn't just want to have a simple Apache test.