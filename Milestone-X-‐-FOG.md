# Milestone X - FOG

- This lab was one of the easier ones, at least in terms of the material we were supposed to cover. 
- First thing I did, was I made another rocky VM. 
- I did this manually to fit the specifications I had been given which looked like this:
 
![image](https://github.com/markheadley87/NET-SYS-SEC-480-01/assets/71234063/de57e146-e2ee-4673-a196-1afd2a407ef4)


- Then I used the prep script found [here](https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/ubuntu-server.sh) 
- Then powered down the VM, took a snapshot called "Base" and put the VM in my "BASEVM" folder to be used to make the clone which would actually run the FOG server. Which that process looked like this:

![image](https://github.com/markheadley87/NET-SYS-SEC-480-01/assets/71234063/334fc24c-baed-4862-99f6-a1f719b7a387)

![image](https://github.com/markheadley87/NET-SYS-SEC-480-01/assets/71234063/ecba209d-071a-4d5f-8662-b6dd87d49133)

-  After creating the clone, I followed these steps to set up the FOG server
1. Create a fog sudo user
2. Name the host (fog)
3. Static IP of 10.0.17.56
4. Add A and PTR records for your fog server on the DC1
5. Configure the second disk
6. Adjust SELinux - permissive or off, and allow FOG needed services through firewall
7. Install FOG (this may take some time, fog installer is slow, be patient!)

Here is a screenshot of a couple of things regarding to how the fog server should look like after all of that

![image](https://github.com/markheadley87/NET-SYS-SEC-480-01/assets/71234063/5c3f9280-cfc5-4177-92ed-24fb36a266e2)

## Target Capture Issues

- This was one of the most infuriating parts of the lab, not because it was difficult, but because the video we had to follow was severely outdated and caused lots of problems. 
- The video starts off by using oneliners to make a capture target, which is made easier because we have a 480utils array of scripts at our disposal so that was fine. 
- The issues arise when we go to boot the capture target clone of xubuntu into BIOS. There are two issues here:
1. ESXI has seemingly update since the video, and we now use ESXI Compatibility 8.0 on all of our VMs which prevented me from booting into legacy bios as shown in the video. I tried getting it to network boot from the EFI bios, but kept pushing me away to the hard disk. Creating a new VM by hand, and setting it to ESXI 6.5 Compatibility like the walkthrough allows you to boot to legacy bios, when taking the packet capture, because of issue #2 below, the xubuntu 22.04 just wouldnt even install while in 6.5 Compatibility mode.
1a. This is what it shows when you try to boot into legacy bios on an ESXI 8.0 Compatibility
 
![image](https://github.com/markheadley87/NET-SYS-SEC-480-01/assets/71234063/b29923eb-e244-4ec0-a958-fd5b5de171a0)

2. Xubuntu has also updated, we now use version 22.04 and not 20.04.

- These issues caused me serious problems when trying to hand make a VM that I could actually capture from. Like I said above, you needed to be in ESXI 6.5 mode to boot to legacy bios, but when I did this, it would cause xubuntu 22.04 to hang randomly while installing it to the hard disk (needed to install it before I could take an image capture because its not a snapshot clone) and just entirely not install.

## Target Capture Solutions..

- I literally just grabbed the 20.04 xubuntu build from [here](https://cdimage.ubuntu.com/xubuntu/releases/focal/release/xubuntu-20.04.6-desktop-amd64.iso) and used that iso to make a new VM. Making the new VM was the same as all the way back in Milestone 1 when we created the xubuntu VM, just with two essential changes...

![image](https://github.com/markheadley87/NET-SYS-SEC-480-01/assets/71234063/e2769abe-93e7-48f8-95d2-642238743ffb)

![image](https://github.com/markheadley87/NET-SYS-SEC-480-01/assets/71234063/1978f10e-e620-42b1-b145-3bc9038285f0)


- Those two changes fixed all my issues, no hiccups, everything went butter smooth. 

## Actually getting the target capture image onto the FOG server

- I went into the FOG server > Image Management > Create New Image
- Followed these settings:

![image](https://github.com/markheadley87/NET-SYS-SEC-480-01/assets/71234063/8f8d7662-80b8-43e3-acf5-9577530c62e1)

- Then we go into the VM, network boot from BIOS, the FOG server should pick it up and show this screen:

![image](https://github.com/markheadley87/NET-SYS-SEC-480-01/assets/71234063/5bc4c5da-7409-4438-b2cc-a837b48cd74e)

- Use the arrow keys to move to the "Quick Registration and Inventory" button, and press enter. 
- Let it boot all the way through, until it shows the screen right after booting from bios like before, then power off the VM for the moment. 
- Once the VM is powered off, we're going to make a new task. 
- Go into the FOG server's web management panel again, navigate to Hosts > List All Hosts
- Then press the yellow upload button:

![image](https://github.com/markheadley87/NET-SYS-SEC-480-01/assets/71234063/b94e712b-4e12-4c32-9a02-0d0c5ad0b80b)

![image](https://github.com/markheadley87/NET-SYS-SEC-480-01/assets/71234063/60df5c73-fd58-41d0-ad18-e66a8bb0e6ac)


- Then we navigate to Tasks > List All Hosts and press the yellow upload button there too. 

![image](https://github.com/markheadley87/NET-SYS-SEC-480-01/assets/71234063/27ce369a-203b-49ff-9d6b-1ff604d63179)

- Once that is done, we network boot the VM again this time, and it should show a page like this:

![Screenshot 2024-04-29 080146](https://github.com/markheadley87/NET-SYS-SEC-480-01/assets/71234063/386fee08-8c3b-40a1-9d19-624578bb0d04)

- Once that finishes, power down the VM again, go back to the FOG web panel. Navigate to Images > List All Images
- It should look like this:

![image](https://github.com/markheadley87/NET-SYS-SEC-480-01/assets/71234063/c32461a0-7c33-4911-9d0c-0cf83d137526)

- The 16.00 GiB (Size of the disk that the VM uses) is important, this shows that the image was fully captured.
- Now you can make a new VM, network boot to the FOG server, and select Deploy Image, and you should have a fully imaged xubuntu VM!

## Deliverables Condensed:
### - Deliverable 1

![image](https://github.com/markheadley87/NET-SYS-SEC-480-01/assets/71234063/dcd920a6-5674-4173-baf3-a1996b77b4d4)

### - Deliverable 2:

![image](https://github.com/markheadley87/NET-SYS-SEC-480-01/assets/71234063/47963996-3794-4898-8009-9d019d5de03a)

### - Deliverable 3:

![Screenshot 2024-04-29 080146](https://github.com/markheadley87/NET-SYS-SEC-480-01/assets/71234063/386fee08-8c3b-40a1-9d19-624578bb0d04)

### Video:
[My rant of a video](https://drive.google.com/file/d/1VaM2ovkTG_rl0jPvVTKOgFtKHlsDd3U-/view?usp=drive_link)



