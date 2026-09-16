**Permissions in Linux**
* r (4) - This file permission allows for a user to read a file but not modify or execute it in any way
* w (2) - This permission allows for modifications to be done to the file, however it doesn't allow any execution.
* x (1) - This permission makes it so the user is able to execute the file.

**Useful commands**
_**Note:** For most of these commands, you are required to be a sudoer._
* groupadd - Creates a group, only argument is the group name, this is done in the format of: "groupadd GROUPNAME".
* chmod - Changes file ownership between users using the aforementioned numbering/lettering system. To modify a file or directory, you must set the owner's permissions, the group's permissions, and everyone's permissions (i.e. anyone not in the group). The first number representing the owner, the second the group, and the third the other users. An example of this would be: "chmod ### FILENAME.EXTENSION".
* usermod - This is able to modify what groups a user is a part of and is done so in the following format: "usermod -aG GROUPNAME USERNAME".
* chown & chgrp - To change file ownership, you must use the chown command in the following format: "chown USERNAME FILENAME.EXTENSION". Similarly done is chgrp which is: "chgrp GROUPNAME FILENAME.EXTENSION".