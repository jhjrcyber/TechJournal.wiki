# What is TCPdump  

Tcpdump is a type of packet analyzer software utility that monitors and logs TCP/IP traffic passing between a network and the computer on which it is executed.  

## Filters  
* N Amount of Bytes 
  * packets longer than N bytes: sudo tcpdump greater #
  * packets less than N bytes: sudo tcpdump less #

* Chaining Filters
  * sudo tcpdump -i ens# dst 192.168.1.1 and port ##

* Protocol
  * sudo tcpdump arp

* Port 
  * sudo tcpdump port ##