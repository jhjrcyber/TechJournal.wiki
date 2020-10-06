**Problem 1**  
Not so "secure" system from no clean up

**Overview**  
Yes I got Redundancy working, and at the end of the day I'm a college student who has other work and other machines with similar configurations I have to look over. Sometimes when editing machines or my architect, Ill forget to clean up after myseld leaving rules or previous configurations. Sometimes these go undetected as the system is still properly configured, but an unused ip address in my dns/nat, etc is still there. Meaning that an attacker can just take that place. Another bad habbit is I never log out, even now someone could jump into the vSphere and mess with my work (though this is more done with the belief others cannot interact with these machines) EX: Vyos 1 still allowing connections from 10.0.17.100, which was my previous virtual ip address for my uX servers before I moved them.
  
**Solutions**  
- During failed attempts and testing to keep a log seperatly and go over the important commands I did. As I would write that Vyos 1 was allowing 10.0.17.100 but it would also say that I moved those machines. Meaning it would be easier to see where I have to edit.  
- Another idea is to get into the habbit of going over relevant machines after each iteration.   

--------
**Problem 2**  
MariaDB  

**Overview**  
Im no expert in using this database program or mysql in general and that has lead to much googling and command repeate. As I have 5 different user with the name 'joe' each have access to the database I was trying to make redundant and give access to WordPress. 
  
**Solution**  
- Learn more. This is in fault to me not knowing the program and during a time crunch and other work to do I can often time just see/copy/paste commands for it, causing this problem  

--------
**Problem 3**
Defaulting to Default  

**Overview**  
From my heartbeat, web services, etc, all the configruations are using the defualts. EX: My Ha machines that have my HAProxy are still using port 80 though in reality it should be listening on a more secure port than that. 
  
**Solution**  
- Taking extra time to ensure that the default options are not the ones being used and are more effort has been made to secure the network further.