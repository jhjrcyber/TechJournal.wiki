The purpose of this tool is to gathers emails, subdomains, hosts, employee names, open ports, and information from different search engines: Google, PGP key servers, and the SHODAN database, etc.
Designed to help Pen-Testers in early stages
***
Syntax:
theHarvester -d [domain name] -l [limit the number of results] -b [data source bing, google, linkedin, twitter]  
_Note_: Kali 2019 onward will not run without proper case "theHarvester"
Other Flags:
* -s: Start at result number X (Default is 0)
* -v: Verify host name via DNS Resolution and search for virtual hosts
* -f: Save results into an HTML, XML, or both
* -n: Perform a DNS reverse query on all discovered ranges
* -c: Perform a DNA brute force for the domain name
* -t: Perform a DNS TLD expansion discovery
* -e: Use this DNS server
* -p: Port scan and check for takeovers
* -h: Use SHODAN database
***
Example Commands  
theharvester -d konami.com -l 500 -b google  
theHarvester -d microsoft.com -b linkedin