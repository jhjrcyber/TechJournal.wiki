Nmap has this useful built in scripting engine (NSE) and categories to choose from. 
More can be found at there's website: https://nmap.org/book/nse-usage.html
***
Example Executions:  
nmap --script auth,vuln,default [network/host]  
* auth: The flag dealing with authentication credentials  
* vuln: Checks for known vulnerabilities  
* default: This uses the deaults so you do not have to use multiplle --script flags/list
***