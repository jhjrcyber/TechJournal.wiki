### Elevate to Privileged EXEC:  
_Switch_> enable  

### Global Configuration:  
_Switch#_ config t OR configure

### Configure multiple ports at a time:  
_Switch(config)#_ interface range FastEthernet 0/#-#  
_Switch(config-if-range)#_ switchport access vlan #  
  
### Turns on routing on multiple switches:  
_Switch(config)#_ interface vlan #  
_Switch(config-if)#_ ip address [ip address] [subnet mask] 

### No Shutdown:  
configure   
interface vlan ###
no shut 

### Create Pool:  
On Server go to Services Tab and Enable DHCP.  
_Note: serverPool is the default pool and cannot be deleted_  
Default gateway is the router for specific vlan. Leave DNS at 0.0.0.0. Double check to make sure using proper Subnet Mask. 
  
### ip helper-address:  
configure   
interface vlan ###
ip helper-address [ip address of DHCP server] 