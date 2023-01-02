# Install KVM (RHEL 9)
### Virtualization Support Checks
    cat /proc/cpuinfo | egrep "vmx|svm"
    lscpu | grep Virtualization
### Installing Required Packages
    sudo dnf update -y
    sudo dnf install cockpit cockpit-machines -y
    sudo systemctl enable --now cockpit.socket
    sudo firewall-cmd --add-service=cockpit --permanent
    sudo dnf install qemu-kvm qemu-img libvirt virt-install libvirt-client virt-top libguestfs-tools -y
    sudo systemctl enable libvirtd
    sudo systemctl start libvirtd
### Add User to _libvirt_ Group (Ability to Create System VMs)
    sudo usermod -a -G libvirt $(whoami)