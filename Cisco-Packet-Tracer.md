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
  
 