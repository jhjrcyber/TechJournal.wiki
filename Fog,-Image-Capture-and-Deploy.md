Link to Result: https://youtu.be/_ocSjJNtoYM
---
## **Overview**
This was super straight forward milestone, however there where a lot of moving parts in configuring and excution so please consult the Index below for the parts that went into this:
* [Baseline Centos and First Boot](https://github.com/jhjrcyber/TechJournal/wiki/Fog,-Image-Capture-and-Deploy#baseline-centos-and-first-boot)  
* [Powershell, PowerCLI and vCenter Connection](https://github.com/jhjrcyber/TechJournal/wiki/Fog,-Image-Capture-and-Deploy#baseline-centos-and-first-boot)  
* [Creating BASE-VMS with PowerCLI](https://github.com/jhjrcyber/TechJournal/wiki/Fog,-Image-Capture-and-Deploy#creating-base-vms-with-powercli)  
* [Installing Fog](https://github.com/jhjrcyber/TechJournal/wiki/Fog,-Image-Capture-and-Deploy#installing-fog)  
* [Capture and Deploy](https://github.com/jhjrcyber/TechJournal/wiki/Fog,-Image-Capture-and-Deploy#capture-and-deploy)  
  
---  
  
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
 
---  
  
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
  
----  
  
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
  
---  
  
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
   
----  
  
## Capture and Deploy 
  
Now that Fog is installed its Finally time to use those BASE-VMS and be able to mass produce clones. To begin create a link clone of one of your Bases' in this example we will be using xubuntu. This clone should be on the SEC440-Wan but you also want to go into VM Options and change in the Boot Options select the box to force the machine into the BIOS setup.  
  
**Prepare Fog Image**  
* In Fog Press the Image button on the top and we are going to create a new image.  
* Call it xubuntu.20.04-f20 or something along those lines.  
* Change the Operating System to the appropriate option in this case Linux.  
* In Image Types select: `Multiple Partition Image - Single Disk (Not Resizable)  
  
Now back on our newly cloned xubuntu machine we are going to start it and make our way towards the Boot menu in the BIOS Setup. Once there we want to move `Network boot from VMware VMXNET3` to the top. Press F10 or bring out the virtual keyboard if that button is linked else where on your physical keyboard.   
  
--------  
**DHCP**  
For those who havent set this up before this lab, before selecting anything on the FOG menu of the booted Clone make sure your dc/windows server has DHCP Scope properly configured.  
* Rules needed: 003, 006, 015, 066, 067  
* Rule 066: is 10.0.17.5  
* Rule 067: is undionly.kpxe  
-----  
Back on our capture-tagret select `Quick Registration and Inventory`. After the FOG is finished and it goes back to the vmware progress bar leave the vm and turn it off and return to the FOG website.  
  
You should now see something if you go to Host and select List All hosts. (_Note:_ If you do note check the capture targets settings it might not be on the network). But if you select the xubuntu host on the Host Image and Update it. Next go into Task Management and create a task that captures (the yellow button with the up arrow). If you go back and boot the machine should load into the Partclone  
![Partclone](https://github.com/jhjrcyber/TechJournal/blob/master/Sec480/Deliverable%205%20download.PNG?raw=true)  
  
This should now be captured. If you where to create a new vm and boot into the FOG menu you should now be able to get a Base image of that Xbuntu even though the vm we created had no os installed. The process can be recreated with the other machines as windows and centos, as the video in the begining demostrates.  
  
---
## **Reflection**  
This was a really fun milestone and once I had the grove it was engaging using fog to create these clones using the base snapshots in the begining. The step after this I want to persure in my free time is use what I learned in other classes and make a full Champlain College network but based on what I have done, as it will give me to see the management from behind the scenes. 