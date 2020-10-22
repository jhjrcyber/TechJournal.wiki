Link to Result: https://youtu.be/7qyWNpU1wDg

---
## Overview + Reflection
This took me longer than I wish to admit. Coder1 did save me some time in creating fw-blue and I learned how to create a Virtual Switch and PortGroup VIA Powershell. Ansible was the thing that took me the longest not because of understanding but because I had small syntax errors that I was not able to catch first few tries and took a second pair of eyes. Though once everything was formatted automating this process with user interaction become a walk in the park despite the fact my code is not always the prettiest.  
  
## 6.1 Blue11 Networking  
This is still using Cloner1.ps1 but with some alteration links to those below:  
  * [Cloner2.0](https://github.com/jhjrcyber/TechJournal/blob/master/Sec480/Milestone6/coder1.ps1)
  * [Cloner Json](https://github.com/jhjrcyber/TechJournal/blob/master/Sec480/Milestone6/cloner.json) 
  
I also had to create a Virtual Switch and PortGroup this was not coded but yet down by hand:  
> Connect-VI -Server  
$switch = "BLUE-LAN"  
$esx_host = Get-VMHost -Name 192.168.3.21 (You'll write your Host Here)  
$vswitch = New-VirtualSwitch -VMhost $esx_host -Name $switch -ErrorAction Ignore  
New-VirtualPortGroup -VirtualSwitch $vswitch -Name $switch  

This is pretty simple to do as you connect to your service, name the switch, desginate the Host and Ignore errors while making the switch. After which you creat a virtual port group with the variables you already have.  
  
## 6.2 Ansible w/ fw-blue11   
[Utility Code](https://github.com/jhjrcyber/TechJournal/blob/master/Sec480/Milestone6/utility.ps1)  

The code above simplifies most of what the deliverables wanted me to do: Change an Adapter on a VM and List It's IP. But before you turn on the new vyos machine make sure it on the right network so DHCP can handle it's IP Address in my case 480-WAN.  
_Note:_ `sudo apt install ansible sshpass python3-paramiko` You'll need that to do these  
  
**Connectivity**
Log onto the new Vyos machine and make sure that it has an approriate IP Address, you'll also have to enable ssh into it: a simple fix for this `set service listen-address 0.0.0.0` but don't save that configuration only commit it, this lets everyone ssh into it and that's a bad security practice. 
  
We need to different files:  
  * [An ansible config](https://github.com/jhjrcyber/TechJournal/blob/master/Sec480/Milestone6/ansible/ansible.cfg)  
  * [A playbook](https://github.com/jhjrcyber/TechJournal/blob/master/Sec480/Milestone6/ansible/ansible_provision.txt)  
_Note:_ 10.0.17.101 was the address my DHCP gave my Vyos  
  
With these two files you should now be able to ssh into your vyos and excute this command: `ansible vyos -m ping -i ansible_provision.txt -u vyos --ask-pass`  
Now this isnt excuting the playbook this is pinging your machine, If you error out you either cannot ssh or your syntax is incorrect.  
  
**Vyos Play Book**  
Now it is time to use the previous file but we need to introduce 2 more file:  
  * [The Configuration](https://github.com/jhjrcyber/TechJournal/blob/master/Sec480/Milestone6/ansible/vyos-config.yml)  
  * [Bash for Config](https://github.com/jhjrcyber/TechJournal/blob/master/Sec480/Milestone6/ansible/vyos/config.sh.j2)  
  
What this is doing is using the variables you have selected in your Playbook and uses the bash file you created to go through your Vyos and do the commands so you don't have too. To run this though you need the proper command: `ansible-playbook -i ansible_provison.txt -u vyos --pass-ask vyos-config.yml.`  
Now if all goes well your Vyos machine should now be 10.0.17.200 with the wan, lan, name server, and the gateway set. 

**DHCP Playbook**  
We should now have tha hang of creating these files and now we need to adjust for setting up dhcp on the new vyos machine:  
  * [The Book](https://github.com/jhjrcyber/TechJournal/blob/master/Sec480/Milestone6/ansible/ansible_production.txt)  
  * [The Configuration](https://github.com/jhjrcyber/TechJournal/blob/master/Sec480/Milestone6/ansible/vyos-dhcp-config.yml)  
  * [The Bash for DHCP](https://github.com/jhjrcyber/TechJournal/blob/master/Sec480/Milestone6/ansible/vyos/dhcp-config.sh.j2)  
  
As one can notice this book is smaller than the other one we used as we only need to point it in the new direction of the Vyos. I decided to create a different file but you are more than welcomed to edit the orginial one to fit the needs of this. Though now we need a new command: `ansible-playbook -i ansible_production.txt -u vyos --ask-pass vyos-dhcp-config.yml`. The same rule from before if everything goes correctly DHCP should now be set on the new Vyos machine for the Blue Pool. You can check on your new machine by:  
> show dhcp server  
netstat -tupan | grep dhcp  
