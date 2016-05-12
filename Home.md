Welcome to the vagrant-libvirt wiki!

The primary documentation can be found here: https://github.com/vagrant-libvirt/vagrant-libvirt/blob/master/README.md

This wiki currently serves as an editable page for basic troubleshooting. Contributions are welcome!

# Troubleshooting
### Common runtime errors
###### could not find capabilities for domaintype=kvm or domaintype=qemu
This error from libvirt indicates that the VM type that vagrant-libvirt wants to create is not supported by the host. You must ensure that your QEMU installation is correct when you get `domaintype=qemu`, and that your hardware supports Intel VT-x or AMD SVM (check CPU capabilities and BIOS settings) when you get  `domaintype=kvm`.
