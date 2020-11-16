# Streisand  
  
Streisand is based on Ansible, it is an automation tool that is typically used to provision and configure files and packages on remote servers. What it does is sets up another server with the VPN packages and configuration. We call the machine that sets up the Streisand server the builder. Think of the builder as "a place to stand."

## Prerequisites  
OS: Linux, MacOS, BSD  
SSH Key:  
    - ls ~/.ssh
    - ssh-keygen

Bootstrap:  
    - sudo apt-get install git python3 python3-venv
OR  
    - sudo yum -y update && sudo yum install -y epel-release  
    - sudo git gcc python36-devel python36-crypto python36-pycurl \ libcurl-devel  
  
## Working  
  - git clone https://github.com/StreisandEffect/streisand.git && cd streisand
  - ./util/venv-dependencies.sh ./venv
  - source ./venv/bin/activate  
  - ./streisand  
  
## Configure  
  ![Configure](https://github.com/jhjrcyber/TechJournal/blob/master/Sec440/config.PNG)  
  ![Data Center](https://github.com/jhjrcyber/TechJournal/blob/master/Sec440/region.PNG)  
  - Follow the instructions to create a Token in the API Tab  
  ![API Key](https://github.com/jhjrcyber/TechJournal/blob/master/Sec440/Capture.PNG)  
  -Connect with a VPN like Putty
  
## Thoughts  
  I struggled to do this but I once it was working it was just like any other VPN