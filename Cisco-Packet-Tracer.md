### Elevate to Privileged EXEC:  
enable  

### Global Configuration:  
config t OR configure

### Configure multiple ports at a time:  
interface range FastEthernet 0/#-#  
switchport access vlan #  
  
### Turns on routing on multiple switches:  
interface vlan #  
ip address [ip address] [subnet mask] 

### No Shutdown:  
configure #  
interface vlan ###
no shut 

### Create Pool:  
On Server go to Services Tab and Enable DHCP.  
_Note: serverPool is the default pool and cannot be deleted_  
Default gateway is the router for specific vlan. Leave DNS at 0.0.0.0. Double check to make sure using proper Subnet Mask. 
  
### ip helper-address:  
configure #  
interface vlan ###
ip helper-address [ip address of DHCP server] 