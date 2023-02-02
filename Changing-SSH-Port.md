# Changing SSH Port

Change the port line in `/etc/ssh/sshd_config`

    #Port 22
to

    Port <port>


***

In RHEL/Fedora, SELinux has to acknowledge the change in port.

    sudo semanage port -a -t ssh_port_t -p tcp <port>


Add firewall rule

    sudo firewall-cmd --permanent --zone=public --add-port=<port>/tcp
    sudo firewall-cmd --reload