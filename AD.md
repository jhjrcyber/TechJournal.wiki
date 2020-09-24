Link to Result: https://youtu.be/a_VGDDm24DQ
---
## **Overview**
This first half of the milestone had use system prepare a windows sever that is to act as the Domain Controller and take a snapshot for future installments of it. We than had to create the DNS and the Active Directory Domain Service. Which was done via Powershell. 

### Windows Server Configuration  
While setting up the Windows when prompted for an Admin sign up create a virtul keyboard or type in the commands `Ctrl + Shift + F3` as this will automatically reboot it past this in a special mode. In this a Systems Box will be there do not interact with it yet. 
Open up CMD and bring up `sconfig`, now there are a few things that have to be done:  
1. Change the Timezone  
2. Change Updates to Manual  
3. Update All until there are no more pending ones. _Note:_ This might take a few restarts  
  
Now open powershell to make a last few configs  
**Windows Capability**  
  ![Config](https://github.com/jhjrcyber/TechJournal/blob/master/Sec480/PowerShell%20config.PNG)  
Download/Start/Startup:  
`Add-WindowsCapability -Online -Name OpenSSH.Server~~~0.0.1.0`  
`Start-Service sshd`  
`Set-Service -Name sshd -StartupType Automatic`  
  
Helpful Commands:  
When you ask for credientials powershell pops up a gui which is difficult when ssh, so this command helps grabs the info from command line- `Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $True`  

`New-ItemProperty -Path HKLM:\Software\OpenSSH -Name DefualtShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force`  
  
Now run Disk Clean Up and Select Everything to run it, after it is run open it up back up and select "More Options" and look to see if any shadow copies still exist before continuing. And now you can pay Attention to that System Properties Tools from the begining. Click the Generalize Box and Switch the Shutdown Option to Shutdown. If an Error shows up reboot the box and do the same thing and it should work this time. Now make a snapshot and Generalization is finished.  
   
### Install ADDS and DHCP w/Powershell  
**Active Directory Domain Service (ADDS)**  
This is easier done than said there are a few commands that are needed and done but while configuring be very careful and remember passwords.  
> PS> Add-WindowsFeature AD-Domain-Services  
PS > Install-ADDSForest -DomainName joseph.local -InstallDns  
SafeModeAministratorPassword: ****** _YourPasswordHere_  
Confirm SafeModeAministratorPassword: ******  
Press A to Select Yes to All
Restart for Promotion to Take Effect
>  

**DHCP**  
Configuring the scope, router and dns server is easy the hardest part you have to ensure you did right is creating A and PTR entries.    
> **DHCP Set Up**  
PS > Install-WindowsFeature -Name 'DHCP' -IncludeManagementTools  
PS > Add-DhcpServerV4Scope -Name "DHCP Scope" -StartRange 10.0.17.101 -EndRange 10.0.17.150 -SubnetMask 255.255.255.0  
PS > Set-DhcpServerV4OptionValue -DnsServer 10.0.17.4 -Router 10.0.17.2  
PS > Restart-service dhcpserver  
>  
This is the hardest part for me and while I personally find it easier to use the gui it is also handy to know how to use powershell if you where to ssh into it instead  
> **A and PTR Entries**  
PS > Add-DnsServerResourceRecordA -Name vcenter -ZoneName joseph.local -IPv4Address 10.0.17.3  
PS > Get-DnsServerResourceRecord -Zone joseph.local -RRType A _Note:_ This is how you check your A records  
PS > Add-DnsServerPrimaryZone -ComputerName DC -NetworkId "10.0.17.0/24" -ReplicationScope Forest _Note:_ This is only to create the zone and does not need to be repeated  
PS > Add-DnsServerResourceRecordPtr -Name "3" -PtrDomainName "vcenter.joseph.local" -ZoneName "17.0.10.in-addr.arpa" -ComputerName DC  
PS > Get-DnsServerResourceRecord -ComputerName DC -ZoneName "17.0.10.in-addr.arpa" _Note:_ How you check your PTR records  
>

---
## **Reflection**  
It's been awhile since I last had to create DHCP and A/PTR entries and its not to often I use PowerShell as I have more Linux based classes. So it was interesting to go back there and see everything go full circle back to freshman year, though I did have to look up notes on how to powershell. 