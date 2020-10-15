Link to Result: https://youtu.be/rItAu3e-rdY  
Link to [Cloner](https://github.com/jhjrcyber/TechJournal/blob/master/Sec480/coder1.ps1) 
---
## **Overview + Reflection**
Forwarn this is not the prettiest code, nor is it the worlds most optimized code though it does achieve what it has too. Using the same outline of code from Milestone 4, I was able to piece together a user interactive version. Though I had to go to their offical wiki to remember some things as how to allow both a lower and upper case version of N for No and how to delete/remove a VM but once that was done there rest was just showing and setting variables.  
  
##  Skeletion Code  
### Setting Variables
After connecting the Vcenter there is an outline I used for all the variables:  
> Write-Host "Please Select the Host"  
$lhost = Get-VMHost  
$lhost.name  
$vmhost = read-host -Prompt "Host Name/Ip Address"  
  
This is me telling the user to find the name from:  
**List Host** `lhost` = Get-VMHost (This grabs the hosts)  
**List Host** `lhost`.**Name Only** `name` (To keep the area clean from most unneeded info)  
  
### Creating VMS  
`$newvm = New-VM -Name "$basevm-linked" -Vm $basevm -LinkedClone -ReferenceSnapshot $snapshot -VMHost $vmhost -Datastore $dstore -Location $folder`  
This is the code I had from the previous milestone, most the code is just filling in those variables and the "-" is so the code and I know how to tell which ones apart.  
But what about making a full clone that actually requires less work  
`$newvm = New-VM -Name "$basevm-base" -Vm $basevm-linked -VMHost $vmhost -Datastore $dstore -Location $folder`  
Instead of using the base as the Vm we used the Linked version and got rid of `-LinkedClone` as we dont want a linked version  
  
### Delete VMS  
`Remove-VM -VM "$basevm-linked"`  
_Note:_ Another reason why I added the "-" is so i didn't accidently remove my actual vms 
