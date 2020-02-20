OpenVAS is another vulnerability scanner however this one is a software. Some of the things it can do are:  
* unauthenticated testing  
* authenticated testing  
* various high/low level Internet and Industrial protocols  
* Performance Tuning
***
Set Up:  
On Command-line: openvas-start  
netstat -nltp: this command is to show that openvasd, openvasmd, and gsad are running. _gsad port should probably 9392_  
    
Login in with:  
User: admin
Password: The password is auto generated, the command below can change it
_sudo openvasmd — –user=admin — –new-password=letmein_ 
***
Configuring Targets:  
In the **Configuration** tab look for **Targets**  
After that find he Start Icon in the blue box  
Give it a name, a host.   
Finish by clicking Create
***
Giving a Task:  
In the **Scan** tab look for **Tasks**  
Once Again look for the Star Icon in the blue Box
Give it a name, and the target you've previously made  
Select your desired **Scan Config** as _Full and Fast_ will get the job done it becomes more detectable  
Finish by clicking Create  
***
Troubleshooting: **503 Service Temp Down**  
There are two options to resolve this _A Quick Fix_ and _A Proper Fix_  

Quick Fix:
* Set the date anywhere from 9/27/2017-2018  
* Stop openvas (openvas-stop)  
* Start it again (openvas-start)  
* Reopen OpenVAS in your browser  
  
Proper Fix:  
- [Regenerate your Cert](https://www.cisco.com/c/en/us/support/docs/unified-communications/unified-communications-manager-callmanager/214231-certificate-regeneration-process-for-cis.html)   
