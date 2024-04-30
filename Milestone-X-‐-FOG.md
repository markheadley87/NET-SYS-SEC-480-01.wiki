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

## Target Capture

- This was one of the most infuriating parts of the lab, not because it was difficult, but because the video we had to follow was severely outdated and caused lots of problems. 
- The video starts off by using oneliners to make a capture target, which is made easier because we have a 480utils array of scripts at our disposal so that was fine. 
- The issues arise when we go to boot the capture target clone of xubuntu into BIOS. There are two issues here:
1. ESXI has seemingly update since the video, and we now use ESXI Compatibility 8.0 on all of our VMs which prevented me from booting into legacy bios as shown in the video. I tried getting it to network boot from the EFI bios, but kept pushing me away to the hard disk. 
1a. This is what it shows when you try to boot into legacy bios on an ESXI 8.0 Compatibility
 
![image](https://github.com/markheadley87/NET-SYS-SEC-480-01/assets/71234063/b29923eb-e244-4ec0-a958-fd5b5de171a0)


2. Xubuntu has also updated, we now use version 22.04 and not 20.04.

- These issues caused me serious problems. 
