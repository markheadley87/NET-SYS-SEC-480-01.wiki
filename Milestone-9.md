# 9.1 Server Core Linked Clone

- I spun up another server through my [480utils](https://github.com/markheadley87/NET-SYS-SEC-480-01/blob/main/480-Utils.psm1) code. Using these functions I have written in:
```
- LinkedClone function first to create a linked clone of dc1
- Set-Network function to place it on the BLUE network
- StartVM Function to turn it on
- Set-WindowsIP function to set the network settings 
```
- After using these functions in my 480 utils, I was then able to proceed onto 9.2

![image](https://github.com/markheadley87/NET-SYS-SEC-480-01/assets/71234063/c36937dd-5578-4773-90ae-1a4e8dc028f5)


[Milestone 9-1 Video](https://drive.google.com/file/d/1diXES50aTlK6ITD7vXfJ_L5va0JezIr_/view?usp=drive_link)

# 9.2 ADDS Deployment

- The main part of this lab was making an ansible playbook to automate the setup of an ADDS setup on a windows server. 
- Once I had written all of the ansible out, with this [playbook](https://github.com/markheadley87/NET-SYS-SEC-480-01/blob/main/dc1-playbook.yml) and this [inventory](https://github.com/markheadley87/NET-SYS-SEC-480-01/blob/main/dc1-inv.yml) file, I was able to successfully have it setup, which looked like this:

![image](https://github.com/markheadley87/NET-SYS-SEC-480-01/assets/71234063/5e4896f9-0108-4942-9791-2aa2a2bb31a6)

![image](https://github.com/markheadley87/NET-SYS-SEC-480-01/assets/71234063/ef610a2f-0351-414b-8dd9-ebe60790f04e)

[Milestone 9-2 Video](https://drive.google.com/file/d/1v4CN54iNfKmUkkTmBGPVyv5dM3qPrdEv/view?usp=drive_link)



