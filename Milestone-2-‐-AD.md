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

[Video](https://drive.google.com/file/d/1ZMH4iV08pShveQeTAP3TYkgBhFE1exSO/view?usp=drive_link)