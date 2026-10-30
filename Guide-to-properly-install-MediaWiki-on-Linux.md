1) Set up Linux server how you normally would (nmtui, SSH security, etc)
2) Follow this article: https://www.howtoforge.com/how-to-install-mediawiki-on-rocky-linux-9/ until the "You will see additional instructions to complete the MediaWiki installation:

    Download the LocalSettings.php file.
    Place the LocalSettings.php on the DocumentRoot directory." step
3) Transfer files from Windows to Linux using this tutorial: https://linuxvox.com/blog/scp-from-windows-to-linux/
4) restorecon -r /var/www/mediawiki
5) Modify to your heart's content