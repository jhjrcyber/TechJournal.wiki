# ESXi Setup

## IPMI and ESXi Configuration
  * Mount CD-Rom Image
    1. Virtual Media -> CD-ROM Image
    2. Insert share Host and Path to Image (make sure it ends in .iso)  
    2.5. If there is a Username and Password needed to access give that information too
    3. Save and then mount Image (Refresh if needed)
* Remote Control
  1. Remote Control -> iKVM/HTML5
  2. F11 To Change to Recently Added CD-Rom 
  3. When Selecting which Storage space to download pick the one with lower Capacity to have more space for future projects. If only 1, select that one  
  4. Contiune through Normal Configuration (Do not forget root password)  
  5. After Installation and Reboot F2 to Configure New Ip/DNS/Hostname  
  6. To Test Browser to newly configured ESXi and log in (root, Password you created)  
## vSwitch and iso Directory Configuration
  * Preperation  
    ~ Go into your data store and upload your intended isos (recommend making a new Directory)
  * Networking  
    1. Create your virtual switches (can have multiple port groups)
    2. Create corresponding port groups and connect them to appropriate switches
    3. Create Virtual Machines Example Configuration Below
      *insert Images later*

## Xubuntu-wan, vyos Configuration