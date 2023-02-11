### Edit the _/etc/sudoers_ or run _visudo_
##### Add the following line

    user     ALL=(ALL)     path_to_command

##### No password needed option

    user     ALL=(ALL)     NOPASSWD: path_to_command


##### Check the syntax by running

    sudo visudo -c