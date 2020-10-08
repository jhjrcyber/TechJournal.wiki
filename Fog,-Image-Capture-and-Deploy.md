Link to Result: https://youtu.be/_ocSjJNtoYM
---
## **Overview**
This was super straight forward milestone, however there where a lot of moving parts in configuring and excution so please consult the Index below for the parts that went into this:
* [Baseline Centos and First Boot](https://github.com/jhjrcyber/TechJournal/wiki/Fog,-Image-Capture-and-Deploy#baseline-centos-and-first-boot)  
* [Powershell, PowerCLI and vCenter Connection](https://github.com/jhjrcyber/TechJournal/wiki/Fog,-Image-Capture-and-Deploy#baseline-centos-and-first-boot)  
* [Creating BASE-VMS with PowerCLI](https://github.com/jhjrcyber/TechJournal/wiki/Fog,-Image-Capture-and-Deploy#creating-base-vms-with-powercli)  
* [Installing Fog](https://github.com/jhjrcyber/TechJournal/wiki/Fog,-Image-Capture-and-Deploy#installing-fog)  
* [Capture and Deploy](https://github.com/jhjrcyber/TechJournal/wiki/Fog,-Image-Capture-and-Deploy#capture-and-deploy)  
  
## Baseline Centos and First Boot  
  
**Configuration**  
Once again I had to download an isos for Centos7 but while setting it up there are a few notes to keep in mind:  
* Set it to an Infrastructure Server  
* Install the OS on the Smaller of the two disk as there are 2 hard drives (remember Thin Provisions)  
* Next Turn the Ethernet On  
  
After these steps you will have to create a User and a Root Password. My user was `deployer` and `joe` each with a different password and I assigned root a common password shared amoungst the cybersecurity systems. Once that was done it was just waiting for it to install.  
  
**Generalization**  
This has to be one of the easier ones to generalize as it utilizes 3 commands:  
1. `yum update` (Updates the packages)  
2. `yum clean all` (Clears the yum cache)  
3. `sys-unconfig` (System turns off immediately and your centos is generalized)  
  
Now that the system is generalized it is time to add it one the system so set the host device to `Client device` and take a snapshot. You know it is ready when the DHCP server give and IP address in the .10X range from the previous lab (example below).  
![Deliverable 1](https://github.com/jhjrcyber/TechJournal/blob/master/Sec480/Deliverable%201.PNG?raw=true) 
 
## Powershell, PowerCLI and vCenter Connection 
  
## Creating BASE-VMS with PowerCLI  
  
## Installing Fog  
  
## Capture and Deploy 
  