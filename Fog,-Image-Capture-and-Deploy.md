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
  
On the Xubuntu-wan it is time to download Powershell and Visual Studioes so we can actually use the screenshots from our vsphere to create clones later in this Milestone.  
  
**Download Powershell**  
> sudo snap install powershell --classic  
sudo snap install code --classic  
code --install-extension ms-vscode.Powershell  
>  
You can test this download by using tphe command `pwsh` or `Powershell` which should launch you into a powershell interface within your xubuntu terminal. Assuming that it was successfully downloaded it is time to use it to download PowerCLI  
  
**Download PowerCLI w/Powershell**  
> PS> Install-Module VMWare.PowerCLI -scope CurrentUser  
Press A to accept All  
> PS> Install-Module VMWare.PowerCLI -ListAvailable (This is to Check)  
Open Visual Studios _Note:_ If it is slow it is okay to increase the RAM of the machine a little to accommodate for it.   
  
**Testing Connection from Powershell to Vcenter**  
> Some house keeping steps first  
PS> Set-PowerCLIConfguration -InvalidCertificateAction Ignore  
Press A to accept All  
PS> Set-PowerCLIConfiguration -ParticipateInCeip $false -Scope User  
  
Now we can connect it to Vcenter:  
`PS> Connect-VIServer -Server vcenter.joseph.local`   
Log in to confirm your server Credentials   
User: administrator@vshepere.local  
Password: *********  
_Note:_ Use your information instead of mine   
  
You can test this by using the `GET-VM` Command  
![Deliverable 2](https://github.com/jhjrcyber/TechJournal/blob/master/Sec480/Deliverable%202.PNG?raw=true)  
  
## Creating BASE-VMS with PowerCLI  
  
This part is actually really easy and can be automated by a code with user interaction however for the sake of documention the following lines of code is how you would do it manually. _Note:_ You have to change but the $basevm and $snapshot variables for each VM you wish to make a snapshot of. All of this is done in Powershell on the xubuntu-wan 
> $basevm = Get-VM -Name "CentOS7-2003"  
$snapshot = Get-Snapshot -VM $basevm -Name "Base"  
$vmhost = Get-VMHost -Name superXX.cyber.local (_Note:_ If you configured vcenter with the ip address use that instead of the superXX.cyber.local)  
$dstore = Get-DataStore -Name datastore2-super11  
$folder = Get-Folder -Name "BASE-VMS"  
$newvm = New-VM -Name "CentOS.7.base.f20.linked" -VM $basevm -LinkedClone -RefrenceSnapshot $snapshot -VMHost $VMHost -DataStore $dstore -Location $folder  
  
You should now see CentOS.7.base.f20.linked in the BASE-VMS folder on vSphere. The reason why the linked is apart of the name is because it is still attached to the orginial virtual machines. So to matigate this we are going to Clone it and call it CentOS.7.base.f20 and bring it into our vcenter on the 480 resource, our datastorage2 (You want to format it thin but Same format as source should work if you have thin provisioned it earlier). And thats it, take a snapshot of the new virtual machine and you now have a baseline that can be used for future cloning. At the end of this mileston all but the vCenter machine should have been copied, example output of what you should see after doing them all below  
![Deliverable 3](https://github.com/jhjrcyber/TechJournal/blob/master/Sec480/Deliverable%203.PNG?raw=true)  
  
## Installing Fog  
  
This is the "meat" of this mile stone and hence there is a lot that has to be done. Going back to the CentOS we created earlier there has to be a little configuration with `nmtui` to add it to the dns and give it a different IP address but after that networking is finished it is time to play around with the disks.  
  
**Managing Drives**  
> fdisj /dev/sdb  
Create a New Partition: n
Select: p  
Hit Enter until you see Command again  
Command: w  
_Note:_ If you use `fdisk -l` you should see your new Partition called /dev/sdb1  
  
**Formate sdb1**  
> mkfs.ext4 /dev/sdb1  
vi /etc/fstab  
add `/dev/sdb1 (tab) /images (tab) ext4 (tab) defaults (tab) 0 0` to the bottom  
_Note:_ Be careful in this file your machine might not boot anymore if you mess up  
mkdir /images
sudo mount -a  
  
**Install Fog**  
Do the following as root:  
> mkdir foginstall  
cd foginstall/  
git clone https://github.com/fogproject/fogproject.git  (_Note:_ if git is not installed; install it now)  
cd /fogproject/bin/  
sudo ./installfog.sh  
  
During this configuration its up to you how you configure it but this is how I did it:  
![fogconf](https://github.com/jhjrcyber/TechJournal/blob/master/Sec480/fog%20config.PNG?raw=true)  
  
However, dont be too ready to push that Enter Button to continue there are a few steps that have to be taken first.  
* Add: ftp, https, mountd, mysql, nfs, proxy-dhcp, rpc-bind, and tftp to your firewall services.  
* `chown -R root:fogproject /images  
  
Now you can install and once you get to install/update you can go to: https://yourfogip/fog/management to press the button and return to the terminal to contiune the installation of fog. (_Note:_ you should be able to go to https://fog/fog/management because of your domain controller). After all is said and done you should be able to log on. (Default User: `fog`, Password: `password`). Go to Users, List All Users, Change Password to give yourself a nice secure password.  Finally click on your dashboard and you should get a similar result:  
![Deliverable 4](https://github.com/jhjrcyber/TechJournal/blob/master/Sec480/Deliverable%204.PNG?raw=true)   
   

## Capture and Deploy 
  