A free and open sourced utility for network discover and security auditing. This tool is used to find hosts and discover services on a network/host by sending packets. 
***
Syntax:  
nmap 192.168.1.1 [network/host]  
***
Host Discovery Options:  
* -sN: Disable port scanning
* -n: NEVER do DNS resolution
* -O: OS detection 
* -A: OS and Services
 
Port Specification:  
* -p # OR -p #-##: port scane or scan a range  
  
Type of Scan:  
* -sS: TCP/SYN port scan
* -sT: TCP connect
* -sU: UDP port scan
* -sA: TCP/ACK port scan  
 
Target Specific:  
* -iL: Scan targets in a file  

Timing and Performance:  
* -T<0-5>: How fast you want to go
* -oS: Displays results in $Cr!pT |<!dd!3  

[[Scripts]]
***
Example Commands:  
nmap -T4 -A 192.168.4.240/28  
nmap -p 80 -iL "C:\\User\\admin\\Desktop\\targets.txt"