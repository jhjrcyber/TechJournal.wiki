Link: https://youtu.be/NTdlcXqSgU4

### Milestone 10 
  
## Configure AWS  
  - Log into your AWS Account and Click on `Account Details` A window similiar to the one below should pop up. Click on AWS CLI and go to the next step  
![AWSCLI](https://github.com/jhjrcyber/TechJournal/blob/master/Sec480/Milestone10/Aws%20Credentials.PNG)  
  
  - On your Ubunutu Machine install python3-pip and the needed awscli 
    - `sudo apt-get install python3-pip`  
    - `sudo pip3 install boto boto3 awscli`  
  
  - Now its time to use the information from the first step:  
> aws configure  
> AWS ACCES KEY ID:  
> AWS SECRET ACCESS KEY: 
> Default region name [none]: for me it was `us-east-1`  
> Default output format [None]: `json`  
  
  - Create a keypair  
![Key Pair](https://github.com/jhjrcyber/TechJournal/blob/master/Sec480/Milestone10/Key%20Gen.PNG)  
  
  - Push the key pair to AWS  
![Key Pair](https://github.com/jhjrcyber/TechJournal/blob/master/Sec480/Milestone10/push%20public.PNG)  
  
### Security Group  
![Create](https://github.com/jhjrcyber/TechJournal/blob/master/Sec480/Milestone10/create%20security.PNG)  
![Add](https://github.com/jhjrcyber/TechJournal/blob/master/Sec480/Milestone10/group%20rule.PNG)  
  
### Create Virtual Machine  
This takes a longer command and a few hops to find the information:  
> aws ec2 run instances --image-id _ami-0885b1f6bd170450_  
> --instance-type t2.micro  
> --count 1  
> --subnet-id _Use `aws ec2 describe-subnets`_  
> --key-name aws-deployer-480  
> --security-group-ids _Use `aws ec2 describe-securtiy-groups`_  
> --dry-run **Optional used to test**  
  
You should get something similiar to this:  
![Instance](https://github.com/jhjrcyber/TechJournal/blob/master/Sec480/Milestone10/dry%20run%20and%20run.PNG)  
  
### SSH into it  
`ssh -i Desktop/aws_keys/aws-deployer ubuntu@ec2-3-238-229-134.compute-1.amazonaws.com`  
  
**Finding Public DNS**  
  1. Using the Amazon Instances UI  
  2. `aws ec2 describe-instances --query 'Reservations[].Instances[].PublicDnsName'  
![Dns](https://github.com/jhjrcyber/TechJournal/blob/master/Sec480/Milestone10/remote%20in.PNG)  
  
## Ansible AWS  
  
`ansible-playbook -i [ansible-aws.txt](https://github.com/jhjrcyber/TechJournal/blob/master/Sec480/Milestone10/ansible-aws.txt) [install_nginx.yml](https://github.com/jhjrcyber/TechJournal/blob/master/Sec480/Milestone10/install_nginx.yml)`  
  
### Overview  
Everything but figuring out Freenom ended up working. This was actually easier than I thought it would be, compared to the other ansible playbooks that I've had to write this was very simple. After this lab I want to learn more about Freenom because offering those domains for free is a service I cannot afford to ignore