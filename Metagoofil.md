This tool is to gather information from extracting metadata from public documents (EX; pdf, docx, pptx)
It searches and then downloads the documents to a local disk
***
Syntax:
metagoofil.py -d [domain name] -l [limit the number of results] -o [location to save files] -f [output file] 
Other Flags:
* -s: Start at result number X (Default is 0)
* -v: Verify host name via DNS Resolution and search for virtual hosts
* -t: Filetype to download (pdf,doc,xls,ppt,odp,ods,docx,xlsx,pptx)
* -h: works with documents in directory
* -n: limit on the files to download
***
Example Commands  
metagoofil -d controlechinc.com -t pdf,doc,ppt -l 200 -n 5 -o /root/Desktop/metagoofil  
metagoofil.py -d konami.com -t pdf,doc,pdf -l 200 -n 15 /root/Desktop/metagoofil/ -f /root/Desktop/metagoofil/result.html