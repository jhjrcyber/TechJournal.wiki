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
      * Be aware of how much Memory and Ram you are allocating to each box, you will quickly run out of resources if you do not heed this.  
      * Also note to use Thin provisioned in the options as this will only use what the box is until it needs more and hits it's max

## Xubuntu-wan, vyos Configuration  
  * Generalization (Getting Ready For Clone) Xubuntu  
    *Side Note: Make sure your System is up to Date  
    * Install Git:$ sudo apt-get install git -y
    * Pull a Generalization script from Git hub: $ git clone https://github.com/gmcyber/480share (do not pull as root)
    * Elavate to Root and CD into new directory from the users files (480share)
    * Bash or chmod it (I will chmod it): $ chmod +x ubuntu-sealer.sh
    * Execute: $ bash ubuntu-sealer.sh OR $ ./ubuntu-sealer.sh
    * CD out 1 Directory and Remove the 480 Share: $ cd .. 
    * rm -rf 480share/
    * Shut it down: $ shutdown -h now
    * Edit the settings so it's back on host device and take a snapshot  
  
  *Setting Up Example: Firewall (vyos)
    *Default user/pass: vyos
    * install image
    * Select Yes
    * Configure to personal prefrence
  * Preparing Example to be cloned (all commands below are for vyos)  
    $ configure  
    $ delete interfaces ethernet eth#-# hw-id  
    $ commit  
    $ save  
    $ set interfaces ethernet eth0 address dhcp  
    $ commit + save
    $ show interfaces (to check you have properly configured)
    * Power off, the machine is now ready to be cloned (the user + password will be copied for each as well)  
  **Example Configuration**  
[Vyos Config](https://github.com/jhjrcyber/TechJournal/blob/master/Sec480/Milestone1/vyoses.config)  
  
## Reflection  
There was a lot to do in the configuration of this Milestone, though the experience was worth it as creation our own version of what we normally use for Champlain classes gave me an insight to some of the setup our classes take to create and control.  It took me a little longer to properly mount my virtual CDROM as it wants you to save than mount but I am more accustomed to mounting checking to see that it has been mounted before saving. After that initial hicccup following the videos and previous experience made installing and creating the virtual networks easy. 