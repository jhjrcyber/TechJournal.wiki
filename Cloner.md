Link to Result: https://youtu.be/rItAu3e-rdY
Link to Cloner: 
---
## **Overview**
This was super interesting and albit a bit difficult, but it was configuring vCenter in the xubuntu-wan which would be connected to the Super Esci system that is hosting it. 

### Configuration  
Getting right into it while you have the VMWare for the 480Share on the xubunutu-wan: 
> cd /Media/joseph/VMware\ VCSA/  
cd vsca-ui-installer/  
cd lin64  
>  

**VMGui Install**:   
* Accept the Terms and keep the default deployment.  
* Point to ESXi through either name or IP and give Username and Password (root, _Password_) _Note:_ If you error youre DNS is probably improperly set up  
* Give it a Name and create a strong password (REMEMBER THIS)  
* Keep it Tiny and place in DataStore2 (Dont Forget to enable Thin Disk Mode)  
* Configure its Network:  
> Network: 480-WAN  
Static IP: 10.0.17.3  
FQDN: vcenter.joseph.local  
Subnet Mask: 24 or 255.255.255.0  
DNS Server: 10.0.17.4  
>  
Wait for Install Stage 1 before heading into Stage 2  
* Synchronize Time Zones (if needed `pool.ntp.org`)  
* Create Single Sign on Domain (SSO)  
> Domain Name: vsphere.local  
Username: Administrator  
Password: ******  
Confirm Password: ******  
 
_Note:_ You WILL have to relog into you vCenter to confirm 
>
  


---
## **Reflection**  
vSphere was giving me difficulties with the name server of my ESXi Server name though it was able to accept it Via it's IP Address which is not a great idea but it is a step Im willing to engage in to continue. There is also note that it is a smart idea to **NOT** Open the xubuntu-wan while in this vSphere Client as it is the one currently on screen and will more or less implode in your face. 
