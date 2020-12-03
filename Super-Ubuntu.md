# Milestone 11 
  
## End of the ESXi  
This almost brought a tear to my eye, there was so much attachment to this all the trial and error and the amount of trial and error, I was sad to blow it all away for Ubuntu Server 20.10  
  
To do this I had to unmount undo what I did in the very begining:  
  *  Mount The New CD-Rom Image  
    1. Virtual Media -> CD-ROM Image   
    1. Click Unmount  
    2. Update to newer .iso  
    3. Save and then mount new Image (Refresh if needed)
  * Remote Control
    1. Remote Control -> iKVM/HTML5
    2. F11 To Change to Recently Added CD-Rom 
    3. When Selecting which Storage space to download pick the one with lower Capacity to have more space for future projects. If only 1, select that one  
    4. Contiune through Normal Configuration (Do not forget root password)  

Finishing off configuring this new Ubuntu Machine I took the lame way out and configured it on the machine itself. However, Something like ansible can be used with something similiar to the code below:  
  
> [ubuntu_server]  
192.168.3.123 hostname=superX lan_ip=192.168.3.X  
>  
> [ubuntu_server:vars]  
> device=eno2  
> gateway=192.168.3.250  
> prefix=24  
> name_server=192.168.4.4  
> domain=cyber.local  
> ansible_user=deployer  
>  
  

### SSH Connection:  
![Passworldless](https://github.com/jhjrcyber/TechJournal/blob/master/Sec480/Super%2011/Deliverable%201.PNG)
  
### Installing Docker:  
Most of the commands can be found [here](https://docs.docker.com/engine/install/ubuntu/)   
Though the commands I did can be found here:  
  
**Prerequisites**  
`sudo apt-get update`  
`  sudo apt-get install \  
    apt-transport-https \  
    ca-certificates \  
    curl \  
    gnupg-agent \  
    software-properties-common`  
  
**Add Docker’s official GPG key**  
`curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`  
  
To Verify that key: `sudo apt-key fingerprint 0EBFCD88`  
  
This command is where we differ from the website on how to install docker just to avoid installation mishapes:  
`sudo add-apt-repository \  
deb [arch=amd64] https://download.docker.com/linux/ubuntu \  
focal \  
stable"`  
  
**Download Docker Engine**  
`sudo apt-get install docker-ce docker-ce-cli containerd.io`  
  
**Test Installation w/ Hello World**  
![Hello Docker](https://github.com/jhjrcyber/TechJournal/blob/master/Sec480/Super%2011/Deliverable%202.PNG)  
  
### Using Docker  

**User Management**  
First thing we need to do is create a user that has sudo, admin and docker privileges:  
`sudo adduser _Name_`    
`sudo usermod -aG _ _ _ _ Name`  
Replace the Blank space with: _adm, sudo, docker_ For each respective role. All three demostrated below  
![id me bartender](https://github.com/jhjrcyber/TechJournal/blob/master/Sec480/Super%2011/Deliverable%203.PNG)  
  
**Docker-Compose**  
  1. Download the Docker Compose:  
    `sudo curl -L "https://github.com/docker/compose/release/download/1.27.4/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose  
  2. Chmod it  
    `sudo chmod + x /usr/local/bin/docker-compose  
  3. Test it w/ Version  
    ![Version](https://github.com/jhjrcyber/TechJournal/blob/master/Sec480/Super%2011/Deliverable%204.PNG)  
  
### SSH File Share  
This was by far the most interesting part of this milestone and takes a fair amount of work on the two machines.  
First on the Xubuntu (not the new Super11) we need to download sshfs with you guessed it:  
`sudo apt-get install sshfs`  
  
On the SuperX you need to clone your github and create a docker directory and cd into it. Don't do anything else  
Back on the Xubuntu machine we need tell it about this place:  
`sshfs joemin@192.168.3.21:TechJournal/Sec480/docker` _Note: You might need to give your password if you skipped the SSHless part_  
now we need to create a file:   
`echo sshfs-test > super11-mount/sshfs-test` _Note:_ this is creating a file with sshfs-test in the document save to the mount and the document is also called sshfs-test  
Now back on SuperX you should see the file in the docker directory and any edits you make and save to it should be observed if a cat on the file is done.  
  
![sshfs](https://github.com/jhjrcyber/TechJournal/blob/master/Sec480/Super%2011/Deliverable%205.PNG)  
  
### Reflection  
This was a simple milestone but an effective one that I want to experiment more on. Setting up docker took me awhile as I failed to notice some small syntact errors and just failed to download. After that was out of the way this was simply setting up an ssh connection but with the worlds easiest fileshare I've ever created and interacted with. And while I'll miss the times ive had with my ESXi I look forward to the new adventures with Centos 20.10