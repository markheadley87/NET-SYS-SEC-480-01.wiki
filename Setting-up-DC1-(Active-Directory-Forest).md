# Setting Up DC1 and Installing an AD Forest
***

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

