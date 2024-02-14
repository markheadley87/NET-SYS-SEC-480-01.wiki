# Setting Up DC1 and Installing an AD Forest
***
### Creating the dc1 VM
* In this lab I will be creating a sysprepped windows server 2019 edition which will be my domain controller for the class. This will take place in my ESXi host environment on my supermicro server that I setup in "Lab 1 - Bare Metal Provisioning"
* To start the install of the dc1 VM, first we are going to pull the ISO from the datastore. 

![image](https://github.com/markheadley87/NET-SYS-SEC-480-01/assets/71234063/0c1c6155-a083-4a6d-ba72-5bc75910ddd8)

_In this image it is under the name "SERVER_EVAL..."_

* These are the settings being used to run the VM, making sure to have the HDD settings on "Thin Provisioned"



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

