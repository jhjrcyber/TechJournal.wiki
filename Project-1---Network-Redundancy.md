Link to Result: https://www.youtube.com/watch?v=kAvR3i8m9XE
---
## **Configuration**
In this Lab there where a few things I had to configure. There where 2 routers running vyos, 2 Xubuntu machines and 1 CentOS, this was also the first lab I had to learn how to configure VRRP (Virtual Router Redundancy Protocol). Everything but the VRRP was a rinse and repeat of previous classes and using `nmtui` for most of the configurations. 

### VRRP 
I had to look this up and used the [Wiki](https://wiki.vyos.net/wiki/VRRP) in basic though this is how I set up my two different interfaces:  
`set high-availability vrrp group Langroup9` / Wangroup9: set high-availability vrrp group $GROUP_NAME  
`set high-availability vvrp group $GROUP NAME vrid ##`  
`set high-availability vvrp group $GROUP NAME interface eth0`  
`set high-availability vvrp group $GROUP NAME virtual-address 10.0.17.79/24`  
There was one more added command I did on my Vyos1 to ensure that when both routers are active it would always be the MASTER  
`set high-availability vvrp group $GROUP NAME priority 255` _Note_ 255 is the Max  
  
### NAT and DNS  
In this half of the configuration I had to forward any HTTP and SSH request be forward to my Web01 machine (which can be found in my LAN interfaces). So for that part of NAT I had to make two seperate rules for the ports I needed 80/22. _Note: For security disable Root_ I also had to do some DNS as there was no dedicated machine handling that I had to allow my `10.0.5.0/24` and `10.0.17.0/24` traffic while also listening to the traffic of my VRRPS.  
  
### MFA  
At first this sounded difficult to implement into my systems but I found it was much easier to do than first anticipated.  
*First: I needed to intstall the repository `sudo yum install https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm1  
* Second: Now I can install the authenticator I decided to go with google `sudo yum install google-authenticator`  
  _Note_ Please Download the Google Authenticator App  
* Third: Launch it and configure your prefrence to set up the proper QR code `google-authenticator`  
>  Do you want me to update your "~/.google_authenticator" file? (y/n) y  
Do you want to disallow multiple uses of the same authentication token? This restricts you to one login about every 30s, but it increases your chances to notice or even prevent man-in-the-middle attacks (y/n) y  
By default, tokens are good for 30 seconds. In order to compensate for possible time-skew between the client and the server, we allow an extra token before and after the current time. If you experience problems with poor time synchronization, you can increase the window from its default size of +-1min (window size of 3) to about +-4min (window size of 17 acceptable tokens). Do you want to do so? (y/n) n  
If the computer that you are logging into isn't hardened against brute-force login attempts, you can enable rate-limiting for the authentication module. By default, this limits attackers to no more than 3 login attempts every 30s. Do you want to enable rate-limiting (y/n) y  
>
Now Before this can be fully intergrated there are two files you have to configure:  
* sudo vi /etc/pam.d/sshd  
  * Add `auth required pam_google_authenticator.so nullok` to the bottom of the file. The flag nullok tells PAM that this authentication is optional. It allows those users without google authentication to still use their ssh key. As such it is an optional thing.  
* sudo vi /etc/ssh/sshd_config  
  * Change `ChallengeResponseAuthentication` to yes  
Restart the sshd: `sudo systemctl restart sshd.service  
---
## **Reflection**  
There where moments that I needed to remind myself how to configure Vyos as it was some time since I last used it, but after that it became easy to just copy and paste my configuration from Vyos1 to 2 and just change the needed IP address and give a less Priority to it's VRRP. Though learning both VRRP and MFA was indeed interesting and less of a hassle than I imagined it being. 