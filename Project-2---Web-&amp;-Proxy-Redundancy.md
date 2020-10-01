Link to Result: https://www.youtube.com/watch?v=dcRbvCyp1kw&feature=youtu.be
---
## **Configuration**
As I did not configure it in the beginning I had to take some time getting the OPT interface configured in my Vyoss' and the two Ubuntu machines I used for HAProxy and Keep Alive D, I know there are other options as Heartbeat but as it has been awhile I wanted to refresh my knowledge of HA, and try out Keep Alive D. 

### VRRP / Keepalived 
This was basically setting up VRRP in vyOS but this time with my Ubuntu machines:  
_Update Your Server_  
`sudo apt-get update`   
`sudo apt-get install linux-headers-$(uname -r)`  
  
_Install Keepalived_    
`sudo apt-get install keepalived`  
  
_Configure_
`sudo vi /etc/keepalived/keepalived.conf` (You can use vim, nano, etc)  
_Note:_ You may have to create this file  
>vrrp_instance VI_1 {  
 &nbsp; state MASTER  
 &nbsp; interface ens180  
 &nbsp; virtual_router_id 159  
 &nbsp; priority 255  
 &nbsp; advert_int 1  
 &nbsp; authentication {  
 &nbsp;  &nbsp; auth_type PASS  
 &nbsp;  &nbsp; auth_pass 1111  
 &nbsp; }  
 &nbsp; virtual_ipaddress {  
 &nbsp;  &nbsp; 10.0.6.10  
 &nbsp; }  
}
>
_Note:_ Priority value will be higher on Master server, It doesn’t matter what you used in state. If your state is MASTER but your priority is lower than the router with BACKUP, you will lose the MASTER state.  
  
_Start Keepalived_  
`sudo service keepalived start`  
  
_Final Step_  
You can check this by `ip addr` as you will see the virtual ip address under the interface you specified. Further testing can be done by brining one down and using `ip addr` on the other 
  
### HAProxy  
HAProxy is a great open source software that load balances and proxy servers for TCP and HTTP applications.    
This was basically setting up VRRP in vyOS but this time with my Ubuntu machines:  
  
_Install HAProxy_    
`sudo add-apt-repository ppa:vbernat/haproxy-1.8`
`sudo apt-get update`  
`sudo apt-get install haproxy`  
  
_Configure_
`sudo vi /etc/haproxy/haproxy.conf` (You can use vim, nano, etc)  
_Note:_ You add these lines at the bottom of this document  
> frontend web-redundancy {  
 &nbsp; bind *:80 (Will use Ha1 server's IP and port 80)  
 &nbsp; mode http  (Using HTTP)  
 &nbsp; default_backend web_servers (Defining server group called "web_servers")  
>  

> backend web_servers  
 &nbsp; balance roundrobin (switches between the webservers)  
 &nbsp; server web01 10.0.5.100:80 check   
 &nbsp; server web02 10.0.5.101:80 check  
>
_Notes:_  
* Flag check: This is creating a Health Check. If a server/service is unresponsive it will not send packets to that system.  
* Most backend servers do not use the standard port 80, further configuration would have to be done to change that
* You can use the `haproxy -c -f /etc/haproxy/haproxy.cfg` command to check if you can restart haproxy 
  
_Restart HAProxy_  
`sudo service haproxy restart`  
    
---
## **Reflection**  
I found this Project to be easier than Project 1 as I knew more of the network and most the ground work had been completed. This was simply adding OPT with the proxies and telling my vyOSs' to redirect the traffic to them rather than web01. 