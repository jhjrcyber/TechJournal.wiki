# Milestone 11 
  Deliverable [Playlist](https://www.youtube.com/playlist?list=PL2CD91JF101NiPGe1RqVkDatJFq6hjXwm)  

## Default and Custom Bridge Networking
  
First we have to find our docker's network connection this can be done by either:  
  - `ip addr` _And search for docker_  
  - `docker network inspect bridge`
  
**Creating Docker Containers:**  
Now that we know our ip address for docker we should now know the range in which our containers will have. Mine was in the 172.17.0.1/16. 
`docker container run --interactive --tty --detach --name nginx# nginx:alpine`  
The initial creation should take a few seconds as docker is geting nginx:alpine but if this command was run again with a different machine it already has it locally and can easily spin one up quicker.  
For this lab we are currently creating a nginx1-3  
  
Now we have to see if these containers where made successfully:  
`docker container ls`  
and
'docker ps'  
You should now see valuable information about your new nginx in these containers.  
  
We need to get in one now to test their connectivity:  
`docker container exec -it nginx# ash`  
It doesn't matter which of the 3 you decided to enter however you should now be able to ping these other machines by ip but not hostnames (currently)  
  
**Creating Bridges**  
Creating a network bridge is extremely easy:  
`docker network create --driver bridge 480-bridge`  
There are other [types](https://www.edureka.co/community/51244/what-are-the-different-types-of-docker-networking-drivers) of drivers but for now a simple standalone is fine.  
We have to disconnect the previous nginx containers from their network and redirect them to this one:  
  1. `docker network disconnect bridge nginx#`  
  2. `docker network connect 480-bridge nginx#`  
  
Now we want our life to be easier and if you already have a network like 480-bridge you simply have to flag that in the orginial creation of the container:  
`docker container run -it -d --name nginx4 --netwokr 480-bridge nginx:alpine`  
  
Now if we go into this nginx4 we should be able to ping the other nginx by host name now:  
  (Get Into Nginx4): `docker container exec -it nginx4 ash  
  (ping) `ping nginx1`  
  
[**Deliverable 1**](https://www.youtube.com/watch?v=vcjsDFXbsZM&list=PL2CD91JF101NiPGe1RqVkDatJFq6hjXwm&index=1&ab_channel=JosephHennigarJr)  
  
**Clean Up for Deliverable 2**  
We have to remove the nginx containers now:  
`docker container rm -f nginx1 nginx2 nginx3 nginx4`  

### Networking and Exposed Ports:  
  
Now we need to expose a nginx container to the web  
`docker container run -it -d --name ngnix-exposed --publish 80:80 --network-bridge ngix:alpine`  
  
After this command you should be able to browse to it by ip or hostname and see the nginx start page.  
Back on the command line you can confirm this by `sudo netstat -tupan | grep 80`  
When you confirm that it is indeed being hosted, delete the container  
  
Now we are going to expose one that is ran by the instance itself:  
`docker container run -it -d --name nginx-exposed --network host nginx:alpin`  
Once again you should be able to browse to your nginx start page  
  
[**Deliverable 2**](https://www.youtube.com/watch?v=ciI2sAh8Oug&list=PL2CD91JF101NiPGe1RqVkDatJFq6hjXwm&index=2&ab_channel=JosephHennigarJr) 
  
**Clean Up for Deliverable 3**    
`docker container rm -f nginx-exposed`  
`docker system prune -a` _Note:_ removes all unused images from your system  
  
### Container Wordpress:  
  
As before we need to create a network:  
`docker network create --driver bridge 480-wordpress`  

Now we need to get docker to install and mysql and wordpress:  
![install msql](https://github.com/jhjrcyber/TechJournal/blob/master/Sec480/Milestone%2012/deliverable%203%20docker.PNG)  
![Wordpress](https://github.com/jhjrcyber/TechJournal/blob/master/Sec480/Milestone%2012/deliverable%203%20docker2.PNG)  
  
You should be able to browse to your server and configure Wordpress  

[**Deliverable 3**](https://www.youtube.com/watch?v=-dMSwc0x8Fg&list=PL2CD91JF101NiPGe1RqVkDatJFq6hjXwm&index=3&ab_channel=JosephHennigarJr)  
  
**Clean Up for Deliverable 4**    
`docker container rm -f nysql1`  
`docker container rm -f wp1`  
`docker system prune -a`  
  
### Docker compose and volumes:  
  
**Docker-Compose**  
The two commands above seem like a handful there is a yml file to save you the time and effort while also offering an amount of coverage from pruning.  
[Docker-compose Yaml File](https://github.com/jhjrcyber/TechJournal/blob/master/Sec480/Milestone%2012/docker-compose.yml)  
  
Now with this file (you can use your fileshare from last milestone) on your super server run it:  
`docker-compose up -d`  
This file does the same excat containers from last deliverable. We can use `docker network inspect` to ensure that the network has created them. Head to your web browser and reconfigure Wordpress. This time though write a blog page.  
We are now going to dig around the volume of this mysql data:  
`docker volume inspect docker_mysql-data`  
sudo ls -l /var/lib/docker/volumes/docker_mysql-data/_data` _Note:_ You should see wordpress in the output.  
  
Now we have to bring down the docker-compose with a simple command:   
`docker-compose down`  
And now the most intimaditing thing if you think you messed up youre going to prune again.
However if we bring back up the docker-compose and go back to our webpage everything should still be there because it was backed up.  
  
[**Deliverable 4 Docker-Compose**](https://www.youtube.com/watch?v=pV_sMZtlycY&list=PL2CD91JF101NiPGe1RqVkDatJFq6hjXwm&index=4&ab_channel=JosephHennigarJr)  
  
  
**Bind-Mount**  
Create a directory named "bind-mount", now this directory needs something so we are going to create a simple index file:  
`echo $(hostname) - $(whoami) > index.html` _Note:_ This should output something like "super11 - joemin"   
  
Now we are going to create a new container with this idex.html page and bind-mount:  
`docker container run --detach --name apache1 --publish 80:80 --$(pwd)/bind-mount:/usr/local/apache2/htdocs/ httpd`  
A quick check of the webpage should reveal the "super11 - joemin" of the index page.  
  
We need to go into the apache1 container:  
`docker container exec -it apache1 bash`  
  
CD into that location /usr/local/apache2/htdocs/. If you `ls` you should be able to see index.html and if you cat it see the super11 - joemin. However this is a bind so if we add:  
`echo change-in-container >> index.html  
  
Both the super machine and the website should reflex this change.  
  
[**Deliverable 4 BIND**](https://www.youtube.com/watch?v=uVQUm6AKa6U&list=PL2CD91JF101NiPGe1RqVkDatJFq6hjXwm&index=5&ab_channel=JosephHennigarJr)   

### NGINX with bind-mount:  
  
Finally we are at the homestrech of this Milestone and using the information we have already learned using nginx instead of apache for the bind directory should be easy.  
`docker container run -it -d --name nginx5 --publish 8080:80 --$(pwd)/bind-mount:/usr/local/apache2/htdocs/ nginx:apline`  
_Note:_ Im doing this on port 8080 because my deliverable 4 is still active  
You should be able to recreate the results of Deliverable 4 in this to test it  
  
[**Deliverable 5 Nginx Bind**](https://www.youtube.com/watch?v=sXDqviMcBSs&list=PL2CD91JF101NiPGe1RqVkDatJFq6hjXwm&index=6&ab_channel=JosephHennigarJr)     



### Reflection  
In my past classes SYS255 and SYS265 we briefly touched docker and I'm pretty sure I messed it up back then, but I did have more a closer verison of success where I was able to use docker to create honeypots. Even so this milestone was very informative and shed some more light on more of what docker is capable of doing. This lab did start with some connection issues and I almost tried to do these results with an AWS instances but my CentOs just had to be pointed at the cyber.local domain. Also while writing the docker-compose.yaml file I was getting an error because environment was spelt enviroment.  