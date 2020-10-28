### Milestone 7.1 Ansible Cent
I just used the same program from before as the ever useful cloner.ps1 

**Push Deployer public keys w/ Ansible**
  * First going to want to copy over the IPs of the new centos machines to the newer provision file 
    * /home/xub/ansible/ansible_provision_7.txt (This is where my file is located)  
     _Note:_ I have two copies a location on machine and from my git hub)  
  * Turn on these machines `Get-VM -Name centos-* | Start-VM`  
  * Use utility.ps1 from last Milestone to obtain the IP/hostname of our started Cents. They should have an IP Address on the 10.0.5.x/24 network if they have been correctly added to the Blue DHCP.  
  * Use ansible to ping the Centos machines `ansible centos_server -m ping -i ansible_provision_7.txt -u deployer --ask-pass`
  * Preparing for future Deliverables:  
  > eval $(ssh-agent)  
  ssh-add  
  
Now that we have done this it is time to finish up this half and run the playbook:  
ansible-playbbok -i ./[ansible_provision_7.txt](https://github.com/jhjrcyber/TechJournal/blob/master/Sec480/Milestone7/ansible_provision_7.txt) -u deployer -K --ask-pass [push-public-key.yml](https://github.com/jhjrcyber/TechJournal/blob/master/Sec480/Milestone7/push-public-key.yml)
  
After the playbook runs successfully you should be able to ssh into your Centos machines.  
  
### Milestone 7.2 Ansible Ubuntu 
Much like we did in the first half we are once again going to use cloner1.ps1 to create these ubuntu machines and utlilty to check their proper IP/Hosts.  

**Playbook Madness
ansible-playbook -i [ansible_provision_7_networking.txt](https://github.com/jhjrcyber/TechJournal/blob/master/Sec480/Milestone7/ansible_provision_7_2.txt) [centos-networking.yml](https://github.com/jhjrcyber/TechJournal/blob/master/Sec480/Milestone7/centos-networking.yml)  
  * [ifcfg file](https://github.com/jhjrcyber/TechJournal/blob/master/Sec480/Milestone7/ifcfg-script.j2)  
   
ansible-playbook -i [ansible_provision_7_2.txt](https://github.com/jhjrcyber/TechJournal/blob/master/Sec480/Milestone7/ansible_provision_7_2.txt) [ubuntu-networking.yml](https://github.com/jhjrcyber/TechJournal/blob/master/Sec480/Milestone7/ubuntu-networking.yml)
  * [netplan yaml file](https://github.com/jhjrcyber/TechJournal/blob/master/Sec480/Milestone7/netplan-script.yaml)  
  
Now you have to understand these two commands are the last thing you have to do to finish this Milestone but there is a lot of behind the sense work going on with the playbook the networking and the network command file. These essentially do the same thing but one is for CentOs and the other is for an Ubuntu system.