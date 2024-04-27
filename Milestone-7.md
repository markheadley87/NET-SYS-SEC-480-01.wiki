# Creating a Rocky BASE vm

- First of all, we downloaded a rocky ISO from the official rocky site, we're specifically looking for the "Rocky-9.1-x86_64-minimal.iso" 
- Once we created a simple VM using the iso in our ESXI host, we ran [this](https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/rhel-sealer.sh) script inside the rocky VM to sysprep it for snapshot creation.
- Once sysprepped, turn the VM off and create the snapshot

# 7.2 DHCP Services on fw-blue1 and a static (or dynamic) route on 480-fw

- The first thing we do here, is we have to create a static route to allow traffic from the main network into the blue network. We do this by creating a static route inside of our 480fw (in my case, a pfsense router). This screenshot is how it should work: 

![image](https://github.com/markheadley87/NET-SYS-SEC-480-01/assets/71234063/8a47e1f4-a5a1-4f67-a767-6f8f606e7abe)

- Then, with the code found in these 3 files [blue-fw1-vars](https://github.com/markheadley87/NET-SYS-SEC-480-01/blob/main/blue-fw1-vars.yml) [vyos-blue](https://github.com/markheadley87/NET-SYS-SEC-480-01/blob/main/vyos-blue.yml) [hosts](https://github.com/markheadley87/NET-SYS-SEC-480-01/blob/main/hosts.yml) I use ansible to configure dhcp on blue-fw1. A successful result looks like this: 

![image](https://github.com/markheadley87/NET-SYS-SEC-480-01/assets/71234063/ee6dfb38-ce0f-489d-ba98-2cdec2c22cc5)

- Making the rocky clones, using my 480 utils, should look like this:

![image](https://github.com/markheadley87/NET-SYS-SEC-480-01/assets/71234063/a28c019e-db43-414e-8c18-f3579d08c7bf)

- Video link for both 7-1 and 7-2 [here](https://drive.google.com/file/d/1ohMIaci2XAWbaMci0Fkuadi64jyDnU6u/view?usp=drive_link)

# 7-3 Post Provisioning Rocky-1-3 with Ansible

- This section was was a little hard, but once I created the necessary requirements for the ansible playbook to work (pre-created deployer user, deployer inside a setup sudo group), it went really smoothly. The ansible playbook and inventory code for this lab can be found here:
- [Playbook Code](https://github.com/markheadley87/NET-SYS-SEC-480-01/blob/main/rocky-ans.yml)
- [Rocky Inv](https://github.com/markheadley87/NET-SYS-SEC-480-01/blob/main/rocky-inv.yml)
- A successful ansible playbook run should look like this:

![image](https://github.com/markheadley87/NET-SYS-SEC-480-01/assets/71234063/ce93de05-62f0-4a4f-b34b-17ac0af05d08)

Link to 7-3 video [here](https://drive.google.com/file/d/17oQymppvjTXwzBCwRt4LZZUW7CoTXhZF/view?usp=drive_link)

# 7-4 Post Provisioning Ubuntu 1-2 with Ansible

- This section was equally as hard, but it did help to learn from the mistakes of last milestone (7-3). 
- I really started to understand what most of the smaller errors meant, especially when they pointed me in a specific direction. 
- My code is here: [Playbook](https://github.com/markheadley87/NET-SYS-SEC-480-01/blob/main/ubuntu-playbook.yml) [ubuntu-inv](https://github.com/markheadley87/NET-SYS-SEC-480-01/blob/main/ubuntu-inv.yml) [netplan](https://github.com/markheadley87/NET-SYS-SEC-480-01/blob/main/netplan.yml.j2)

- Here's what it looked like when it worked:

![image](https://github.com/markheadley87/NET-SYS-SEC-480-01/assets/71234063/ee7f84d7-92d3-42fc-92a4-006a7e670cea)

- It errored out because once it applied the netplan, the IP's changed to being the static 30 and 31, therefore it wasn't able to access the boxes.

- Link to 7-4 video [here](https://drive.google.com/file/d/1t14bPg1ul0AoYHFLrAI2EaWoPQ4fCWAT/view?usp=drive_link)


