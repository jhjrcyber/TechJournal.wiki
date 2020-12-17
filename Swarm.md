[Video Demo](https://youtu.be/HMt7JqxwBX8)  
  
## Milestone 13 Swarm and Overlay Networks  
  
There is not a lot you have to do in this last milestone, but I did blow away my Ubuntu Box that had the key-pair and everything so I had to follow my [AWS and Ansible](https://github.com/jhjrcyber/TechJournal/wiki/AWS-and-Ansible) page to quickly recreate the envirmont but didn't make new virtual machines (yet).  
  
### AWS and swarm init  
  
**Checking Credentials**  
If you weren't like me and accidently destroyed the base of which you had before than you can test if you are still connect via:  
`aws sts get-caller-identity`  
  
**Create Security Group**  
We need a new security group called 480swarm which you should remember how to do from AWS and Ansible but a reminder:  
`aws ec2 create-security-group-ingress --group-name 480Swarm --description "Courtesy of AWS-CLI"  
  
Now we need to make sure that only our machine can get there through port 80:  
"aws ec2 authorize-secuirty-group-ingress -group-name 480Swarm --protocol tcp --port 80 --cidr [IP Address](https://whatismyipaddress.com/).0/24"  
`aws ec2 create-security-group-ingress --group-name 480swarm --protocol tcp --port 22 --cidr 0.0.0.0/0`  
We will be adding more rules later  
  
**Creating 3 Instances**
_Note:_ You may need to update your subnet-id and you need to find the new id for your 480Swarm Id.  
> aws ec2 run instances --image-id ami-0885b1f6bd170450  
> --instance-type t2.micro  
> --count **3**  
> --subnet-id Use aws ec2 describe-subnets  
> --key-name aws-deployer-480  
> --security-group-ids Use aws ec2 describe-securtiy-groups  
> --dry-run Optional used to test  

Give those a machines a few minutes to spin up  
  
**Swarm**  
Once those have been spun up find their public DNS names and private IPs, brush off that ansible knowledge and get ready.  
  
First create an ansible inventory like this one: [swarm-lab.txt](https://github.com/jhjrcyber/TechJournal/blob/master/Sec480/Milestone13/swarm-lab.txt)  
You should be able to use ansible to ping these machines:  
`ansible swarm -m ping -i swarm-lab.txt`  
_Note:_ If youre getting rejected SSH into them individually and try again.  
  
Now we have to install docker and docker_compose to these ubuntu machines, now you can go to each one and manually do it or follow these steps and let ansible do the work:  
  - [install-docker.yml](https://github.com/jhjrcyber/TechJournal/blob/master/Sec480/Milestone13/install-docker.yml)  
  - [compose.sh](https://github.com/jhjrcyber/TechJournal/blob/master/Sec480/Milestone13/compose.sh)  
  - [docker.sh](https://github.com/jhjrcyber/TechJournal/blob/master/Sec480/Milestone13/docker.sh)  
    _Note:_ You can make this yourself by copying [This](https://get.docker.com)  
  
Now with these files you should be able to execute it:  
`ansible-playbook -i swarm-lab.txt install-docker.yml`  
  
Once installed check to see if they are there:  
Docker: `ansible all -a "docker version" -i swarm-lab.txt -u ubuntu`  
Docker-Compose: `ansible all -a "docker-compose version" -i swarm-lab.txt -u ubuntu`  
  
**Swarm Init**  
SSH into these machines it helps if all three are on different tabs of terminal. To make telling them apart easy echo a simple text file with Swarm 1, 2, 3.  
  
On Swarm1 we need to start swarm:  
`docker swarm init`  
Copy the command and paste it on the other 2 ubuntu boxes.  
Back on Swarm1 you should see the other two have successfully joined with a:  
`docker node ls`  
  
Though for the purpose of this milestone we need them to have the manager role:  
`docker node update ip-whatever --role manager`  
  
Once you've done this it should look like this  
![Deliverable 1](https://github.com/jhjrcyber/TechJournal/blob/master/Sec480/Milestone13/Deliverable%201.PNG)  
  
**More Security Rules**  
We have to add a few more rules now that we have this set up:  
`aws ec2 create-security-group-ingress --group-name 480Swarm --protocol tcp --port 2377 --source-group 480swarm`  
`aws ec2 create-security-group-ingress --group-name 480Swarm --protocol udp --port 7946 --source-group 480swarm`  
`aws ec2 create-security-group-ingress --group-name 480Swarm --protocol tcp --port 7946 --source-group 480swarm`  
`aws ec2 create-security-group-ingress --group-name 480Swarm --protocol udp --port 4789 --source-group 480swarm`  
`aws ec2 create-security-group-ingress --group-name 480Swarm --protocol tcp --port 3306 --source-group 480swarm`  
  
### Overlay Networks  
  
**Create Overlay**  
To create a network overlay:  
`docker network create --driver Overlay 480-Overlay`  
  
To check that this is done:  
`docker network ls`  
You should the one you made and one that was created by the swarm.  
  
**Wordpress**  
  
Wordpress database:  
`docker service create --name wordpress_db --network 480-Overlay -e MYSQL_PASSWORD=1BadPassword! -e MYSQL_DATABASE=wordpress -e MYSQL_USER=wordpress -e MYSQL_PASSWORD=1BadPassword! mysql5.7`  
Wordpress service:  
`docker service create --name wordpress --network 480-Overlay -e WORDPRESS_DB_HOST=wordpress_db:3306 -e WORDPRESS_DB_USER=wordpress -e WORDPRESS_DB_PASSWORD=1BadPassword! -e WORDPRESS_DB_NAME=wordpress -p 80:80 wordpress:latest  
  
To check that we have these services installed:  
`docker service ls`  
  
To get the data of the individual:  
  - `docker service ps wordpress`  
  - `docker service ps wordpress_db`  
  
It should look something like this  
![Deliverable 2](https://github.com/jhjrcyber/TechJournal/blob/master/Sec480/Milestone13/Deliverable%202.PNG)  
  
### Reflection  
This was the very last Milestone of Sec480 and while my initial hickup of having to reinstall ansible and reconnect my key pair this was a nice one to leave off at. It feel redundant like what we practiced in the begining. We used ansible and learned about swarm and touched more on what docker could do which is pretty impressive.
