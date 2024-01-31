# Bare Metal Provisioning

***

### Setting up the ESXi

* After plugging in the USB with ESXi version 8.0.0, I went and booted off of the USB to start the install process, making sure to clear any old drives or information still store on the server. The server was accessed through the IPMI which my particular server was designated the ip: 192.168.7.157
![image](https://github.com/markheadley87/NET-SYS-SEC-480-01/assets/71234063/8e670036-cda0-4634-aed7-eb01bb0d9cab)
![image](https://github.com/markheadley87/NET-SYS-SEC-480-01/assets/71234063/7e990476-ab9a-4710-b19a-f9ec68d2f3f4)
* After installing the appropriate version of ESXi, I created a user called "root" with a password of my choosing.
* Going to 192.168.7.21 while on the correct network through google brings me to the VMware ESXi host panel. 
![image](https://github.com/markheadley87/NET-SYS-SEC-480-01/assets/71234063/4527cdbc-d21a-4bd7-b01d-70e2ac369630)

***

### Setting up VMs

* Now that the ESXi is fully installed and I can login, I can start creating VMs, configuring network settings, and setting up datastores.
![image](https://github.com/markheadley87/NET-SYS-SEC-480-01/assets/71234063/b4205a00-b4ad-4104-b479-a31440db5b07)
![image](https://github.com/markheadley87/NET-SYS-SEC-480-01/assets/71234063/4ae5418e-2ca5-4698-8b48-76bb477cd65e)
* Once the datastores and the port groupings were created, I then went and started creating a pfsense firewall for all of the future devices to connect to. 
![image](https://github.com/markheadley87/NET-SYS-SEC-480-01/assets/71234063/6ebf204e-e38b-4e8c-a6d3-26bd2f5f071c)
* I make sure to connect the appropriate network adapters needed to connect the firewall to the internet
![image](https://github.com/markheadley87/NET-SYS-SEC-480-01/assets/71234063/8fbaa55f-e93a-4d8c-8c5b-b19993d285ce)
* After that, I boot up the firewall to configure the WAN and LAN settings as well as the upstream gateway for the VM to connect to the wider internet

![image](https://github.com/markheadley87/NET-SYS-SEC-480-01/assets/71234063/76d76bb1-6da3-4a38-80f4-8e856cd1d1c5)
* The upstream gateway is: 192.168.7.250
* Now lets check if the fw can ping the wider internet

![image](https://github.com/markheadley87/NET-SYS-SEC-480-01/assets/71234063/b253332c-7002-4b8f-a60a-752a78425449)

* Now that that is setup, lets create the ubuntu VM

![image](https://github.com/markheadley87/NET-SYS-SEC-480-01/assets/71234063/f47cd15b-43f5-4cfb-a1c2-6fad2b1d2dc7)

* The ubuntu VM is create, and a user named "Mark" is what I use to sign in. 

![image](https://github.com/markheadley87/NET-SYS-SEC-480-01/assets/71234063/6cf14947-61b5-4f2a-8ebb-3e4f8b01beb5)

* Once logged in, I setup my network settings through the network GUI.

![image](https://github.com/markheadley87/NET-SYS-SEC-480-01/assets/71234063/81404cb1-4302-4afc-9639-3563eedd4d76)

* As well as making my user a sudo user with the command: ```sudo usermod -aG sudo mark```.

![image](https://github.com/markheadley87/NET-SYS-SEC-480-01/assets/71234063/1a978b01-1cd0-48d5-a45b-a55605f166f2)

* I also made sure the ubuntu VM can browse to the ```champlain.edu``` website.

![image](https://github.com/markheadley87/NET-SYS-SEC-480-01/assets/71234063/ac56b0b8-96a0-44b2-93c6-cf215efe28ae)




