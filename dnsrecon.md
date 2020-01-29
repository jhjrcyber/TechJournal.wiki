DNSRecon is an extremely powerful and versatile tool. It performs a recon check on dns records to find information as DNS servers, IP ranges, configured zones, etc.  
***
Syntax:
dnsrecon -d [domain name] 
Other Flags (I've used):
* -s: Start at result number X (Default is 0)
* -v: Verify host name via DNS Resolution and search for virtual hosts
* -t: Type of enumeration to perform  
** axfr (zone transfer)  
** std (ip address of a mail server)
* -v: Enable verbose

***
Example Commands  
dnsrecon -d konami.com -t std  
dnsrecon -d controltechinc.com  