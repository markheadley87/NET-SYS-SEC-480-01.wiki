# Setting Up DC1 and Installing an AD Forest
***
### Creating the dc1 VM
* In this lab I will be creating a sysprepped windows server 2019 edition which will be my domain controller for the class. This will take place in my ESXi host environment on my supermicro server that I setup in "Lab 1 - Bare Metal Provisioning"
* To start the install of the dc1 VM, first we are going to pull the ISO from the datastore. 

![image](https://github.com/markheadley87/NET-SYS-SEC-480-01/assets/71234063/0c1c6155-a083-4a6d-ba72-5bc75910ddd8)

_In this image it is under the name "SERVER_EVAL..."_

* These are the settings being used to run the VM, making sure to have the HDD settings on "Thin Provisioned"

![image](https://github.com/markheadley87/NET-SYS-SEC-480-01/assets/71234063/f675db4e-7b8f-413d-8179-249b999b2bac)

* We are now going to power on the VM and enter the boot menu, making sure to boot normally. 

![image](https://github.com/markheadley87/NET-SYS-SEC-480-01/assets/71234063/08c250e6-be82-4123-8cd4-bbb8527bf80e)

* We are now going to go through the windows server boot manager like normal. The screenshots below will have the settings used.
* Click "next", then on the window after that press "Install Now"

![image](https://github.com/markheadley87/NET-SYS-SEC-480-01/assets/71234063/2861e464-0301-46ca-be90-188e49c63d90)

![image](https://github.com/markheadley87/NET-SYS-SEC-480-01/assets/71234063/b084afa0-672d-4a9c-b980-cacd986a9c20)

* We are going with the "Standard Evaluation Desktop Experience" version 
* Accept the License terms and Agreements
* Click "Custom" install

![image](https://github.com/markheadley87/NET-SYS-SEC-480-01/assets/71234063/31a40748-b5a5-4b79-ba29-906a35f262f2)

* There should only be one drive, select that

![image](https://github.com/markheadley87/NET-SYS-SEC-480-01/assets/71234063/a18253b4-35a3-41d2-915c-bff3b8e357a6)

* The system will now restart
* Once at the screen below, press ```CTRL+SHIFT+F3``` to enter sysprep mode

![image](https://github.com/markheadley87/NET-SYS-SEC-480-01/assets/71234063/a6166a41-b295-4cb7-9c5c-e92fd9b36887)

* This is the screen that it should bring you to, make sure to not click out of the window in the center

![image](https://github.com/markheadley87/NET-SYS-SEC-480-01/assets/71234063/b27f5020-2a35-4704-abd4-7b645b091563)

* Now that we are in the sysprep menu, there are some things we need to setup.
* Open up powershell and type ```sconfig``` into it

![image](https://github.com/markheadley87/NET-SYS-SEC-480-01/assets/71234063/f54c0ab1-9f39-483e-afd9-05837fa9085c)

* Once inside sconfig, we will do these preperations:

 > Select 5: Change to manual windows updates

![image](https://github.com/markheadley87/NET-SYS-SEC-480-01/assets/71234063/35d73863-d8ae-4372-80ce-5b9bd33c33eb)

 > Select 9: Change timezone to Eastern

![image](https://github.com/markheadley87/NET-SYS-SEC-480-01/assets/71234063/dbe37273-d61d-494f-bbcc-094b533f55d2)

 > Select 6: Install updates - ALL

![image](https://github.com/markheadley87/NET-SYS-SEC-480-01/assets/71234063/23c70c7e-952b-48ec-a0a5-189d3b2ed07a)

* Make sure to press "No" when asked to restart, and recheck for udpates

![image](https://github.com/markheadley87/NET-SYS-SEC-480-01/assets/71234063/ac9b1c67-926d-4ada-aeb2-9e74f9821fad)

* Repeat 6 (above) until there are no more updates to install which should look like this:

![image](https://github.com/markheadley87/NET-SYS-SEC-480-01/assets/71234063/b5a53d5c-cfb1-46c9-9b23-2f2133e61e39)


### Powershell Commands:

**Installing AD:**
```
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools
```
**Installing the AD Deployment Module:**
```
Import-Module ADDSDeployment
```
**Creating the Forest**
```
Install-ADDSForest -DomainName "domain.local"
```

# 4.1 SSO Login

Unfortunately I don't have the certificate commands stored, but the user for ldap authentication is in my domain as this user:

![image](https://github.com/markheadley87/NET-SYS-SEC-480-01/assets/71234063/e7593009-a9ea-43e6-af46-552b0fd9355b)

- This user is stored in a folder separate from "Users" or "Computers" folder. It's stored in a "480" folder which is specific to the ldap user. 
- Once that user was created, I was able to add a new Identity source in VCenter
- Since I can't figure out how to add one for showcase without overriding my own, here's how it would have been laid out in text:

> - Identity source type: Active Directory over LDAP
> - Identity source name: dc1-mark
> - Base distinguished name for users: OU=Accounts,OU=SEC-480,DC=mark,DC=local
> - Base distinguished name for groups: OU=Accounts,OU=SEC-480,DC=mark,DC=local
> - Domain name: mark.local
> - Username: vcenterldap@mark
> - Primary server URL: ldaps://dc1.mark.local 

- Then it would ask for a cert that I created for the LDAP user, which would be inserted after this.

# 4.2 Powershell and Linked Clones

- Installing powershell dependencies onto xubuntu was relatively simple, the installation flowed with these commands:
- This command installs powershell through terminal

`sudo snap install powershell --classic`

`pwsh`

- Then this command sequence from [here](https://greenmountaincyber.com/docs/topics/vmware/powercli/xubuntu-dependencies/) installs the powershell libraries so we can actually use it. 

`Install-Module VMware.PowerCLI -Scope CurrentUser
Get-Module VMware.PowerCLI -ListAvailable
Set-PowerCLIConfiguration -InvalidCertificateAction Ignore
Set-PowerCLIConfiguration -Scope User -ParticipateInCEIP $false`

- Then we use the powershell to connect to our vcenter server:

`pwsh` - This is to set us into powershell

`$vcenter="vcenter.mark.local"
Connect-VIServer -Server $vcenter`

![image](https://github.com/markheadley87/NET-SYS-SEC-480-01/assets/71234063/5070a947-27eb-46f8-9053-685e5b8a1e40)

- Then using another command sequence found [here](https://greenmountaincyber.com/docs/topics/vmware/powercli/extracting-snapshots/) I create a simple linked clone:

```
 $vm=Get-VM -Name server.2019.base
 $snapshot = Get-Snapshot -VM $vm -Name "Base"
 $vmhost = Get-VMHost -Name "192.168.7.21"
 $ds=Get-DataStore -Name datastore-super11
 $linkedname = "{0}.linked" -f $vm.name
```

- Then using those variables, we can create a linked clone with this oneliner:

`$linkedvm = New-VM -LinkedClone -Name $linkedName -VM $vm -ReferenceSnapshot $snapshot -VMHost $vmhost -Datastore $ds`

- With that linked clone, we can now create a full clone as well with this one liner:

`$newvm = New-VM -Name "server.2019.base.v2" -VM $linkedvm -VMHost $vmhost -Datastore $ds`

- And now finally, removing the linked clones:

`$newvm | New-Snapshot -Name "base"
$linkedvm | Remove-VM`
 
# 4.3 Ubuntu Server AXM

- I downloaded the ISO from [here](https://old-releases.ubuntu.com/releases/22.04.1/) for ubuntu server
- Then once downloaded, I add it to the datastore:

![image](https://github.com/markheadley87/NET-SYS-SEC-480-01/assets/71234063/b47be2ca-6c4f-452e-8b85-086eb575c673)

- Once I added the the iso to the datastore storage, I then created a VM through vcenter:

![image](https://github.com/markheadley87/NET-SYS-SEC-480-01/assets/71234063/2bc700a0-9f93-46bc-b063-053e13c5b26d)

![image](https://github.com/markheadley87/NET-SYS-SEC-480-01/assets/71234063/2978d4f8-5633-4581-88b4-273e97a31077)

- Once the VM is created, I booted it up and followed the steps:

![image](https://github.com/markheadley87/NET-SYS-SEC-480-01/assets/71234063/503a8279-dafa-4429-be9c-21e466669191)

![image](https://github.com/markheadley87/NET-SYS-SEC-480-01/assets/71234063/2e0eeea1-7eed-442d-ab2d-168f2cd51761)

- You can see above that the VM has grabbed a DHCP address on the 10.0.17.0/24 network!
- I then pressed enter through the proxy and mirror questions, basically skipping them

![image](https://github.com/markheadley87/NET-SYS-SEC-480-01/assets/71234063/ab9dfacb-bff3-423f-be6d-0c3f984a0809)

![image](https://github.com/markheadley87/NET-SYS-SEC-480-01/assets/71234063/430859ab-d5d5-49a6-880b-dc663e891776)

![image](https://github.com/markheadley87/NET-SYS-SEC-480-01/assets/71234063/ccc14c9d-559f-444f-8074-1ec7f80f9765)

![image](https://github.com/markheadley87/NET-SYS-SEC-480-01/assets/71234063/63a96caa-c71b-40ff-8dad-1f8fbf18f5c6)

![image](https://github.com/markheadley87/NET-SYS-SEC-480-01/assets/71234063/724aa256-c853-4db5-b676-e43497af19ec)

- Then default for "Featured Server Snaps"

- I then rebooted the server once done, and removed the datastore ISO from the VM and let it boot from "Host Device"
- I then SSH'd into the server to run some commands to prep it to be a baseVM
- I ran these commands to remove IPv6

```
sudo sysctl -w net.ipv6.conf.all.disable_ipv6=1
sudo sysctl -w net.ipv6.conf.default.disable_ipv6=1
sudo sysctl -w net.ipv6.conf.lo.disable_ipv6=1
```

- Then using this [script](https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/ubuntu-server.sh), use wget to download it onto the ubuntu server.
```
wget https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/ubuntu-server.sh
```
- Then run it. 
```
bash ubuntu-server.sh
```
- I then had to type my sudo password in about 8 times to run all the commands in the script

![image](https://github.com/markheadley87/NET-SYS-SEC-480-01/assets/71234063/839c7942-bc3f-4ccc-b124-c865ccc8a91e)

- I then shut down the VM so I can use it for cloning
- Then I ran my linked clone script in my 480Utils script (Yes this is from a future milestone) 
- It did ask me to create a base snapshot, which I said yes to
- Once the clone is fully created, I logged in to see if it got given a DHCP address

![image](https://github.com/markheadley87/NET-SYS-SEC-480-01/assets/71234063/ed2c7e87-3fd2-4a22-b5d2-dec067ace2f4)

[Video Proofs](https://drive.google.com/file/d/1KHJB-hm6pN8dyD-Xtgq1FJBfY7BcV3a8/view?usp=drive_link)






 


