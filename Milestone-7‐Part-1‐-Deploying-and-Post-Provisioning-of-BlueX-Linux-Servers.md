# Creating a Rocky BASE vm

- First of all, we downloaded a rocky ISO from the official rocky site, we're specifically looking for the "Rocky-9.1-x86_64-minimal.iso" 
- Once we created a simple VM using the iso in our ESXI host, we ran [this](https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/rhel-sealer.sh) script inside the rocky VM to sysprep it for snapshot creation.