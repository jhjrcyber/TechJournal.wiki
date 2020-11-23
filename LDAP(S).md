# Overview  
Ldap is a power thing, that i couldnt get to connect while all other documentation supports that what I have done should have worked. I under stand the basics of it with LDAP will transfer your password in plain text over the port 389/TCP but using LDAPS with port 636/tcp has the password encrypted  

# Configure  
## Configuring LDAPS  
  
### Xubuntu-lan  
Creat the Certificate  
  1. `openssl genrsa -aes256 -out ca.key 4096`  
  2. `openssl req -new -x509 -days 3650 -key ca.key -out ca.crt`  
  -Note:- Now you have to push that ca.crt to your AD  
  
### AD  
We Have to import that certificate now:  
  1. Open Manage Computer Certificates  
    - Either by the name on the search  
    OR  
    - Open Run and `certmgr.msc`  
  2. Import ca.crt to Trusted Root Certification Authorities\Certificates  
  3. Create a Client Certificate with `certreq -new request.inf client.csr`  
  
**request.inf**  
_Note: ACTIVE_DIRECTORY_FQDN is where you have your qualified domain name_
>[Version]  
Signature="$Windows NT$"  
>    
>[NewRequest]  
Subject = "CN=ACTIVE_DIRECTORY_FQDN"  
KeySpec = 1  
KeyLength = 2048  
Exportable = TRUE  
MachineKeySet = TRUE  
SMIME = FALSE  
PrivateKeyArchive = FALSE  
UserProtected = FALSE  
UseExistingKeySet = FALSE  
ProviderName = "Microsoft RSA SChannel Cryptographic Provider"  
ProviderType = 12  
RequestType = PKCS10  
KeyUsage = 0xa0  
>  
>[EnhancedKeyUsageExtension]  
OID = 1.3.6.1.5.5.7.3.1 ; Server Authentication  
  
As before push client.csr to Xubuntu-Lan  
  
### Back to Xubuntu-lan  
  
We need to create another file  
**v3ext.txt**  
>keyUsage=digitalSignature,keyEncipherment  
>extendedKeyUsage=serverAuth  
>subjectKeyIdentifier=hash  
  
Now: `openssl x509 -req -days 3650 -in client.csr -CA ca.crt -CAkey -ca.key -extfile v3ext.txt -set_serial 01 -out client.crt`  
_Note:_ To check this was done correctly run `openssl x509 -in client.crt -text` and look for the these X509v3 Flags  
  - Key Usage: Digital Signature, Key Encipherment  
  - Extended Key Usage: TLS Web Server Authentication  
  - Subject Key Identifier  
  
And push that client.crt to the AD  
  
### Back on the AD  
  
We have to add this to the Manage Computer Certificates under the Personal\Certificates. This can be done by either:  
  - `certreq -accept client.crt`  
  OR  
  - All Tasks -> Import  
  
Reboot the Server  
  
## LDAP-ing  
So Let it be known this is where I couldn't get anything to work and still troubleshooting but having a tough time as everything seems fine. But I can tell you have to install/use 3 different options:  
  
**1. Apache Directory Studio**  
  Follow this [Link](https://directory.apache.org/studio/download/download-linux.html).  
After downloading this we can unpack it. `tar -xzvf ApacheDirectoryStudio-2.0.0.v.20200411-M15-linux.gtk.x86_64.tar.gz && cd ApacheDirectoryStudio`  
  
Once the program is installed and you are in the correct Directory we have to run the program: `./ApacheDirectoryStudio`  
  
To make an SLDAP connection, click LDAP -> New Connection in the top navigation bar. Name the connection, and enter in the IP address for the server you are connecting to in the Hostname: field (10.0.5.5). Set the port to 636 (This is LDAPS the secure version), and the encryption method to Use SSL encryption.  
Click the small Certificate Validation link. Add the client certificate that we've created. Apply and Exit

Now we have to give the user and password and check the connection. (this is the part I couldn't do)

If everything goes well the rest should be taken care of automatically.  
  
2. JXplorer  
  - `sudo apt-get update -y`  
  - `sudo apt-get install -y jxplorer`  
  
Now that it is downloaded open the app  
  
Adding a new Open LDAP/DSML Connection:  
  - Add the host 10.0.5.5  
  - Base DN: DC=Joseph.DC=Local  
  - Set Security Level to User + Password  
  - User DN: user1@joseph.local  
  - Password: *********  

3. ldp.exe  
  From connection select _Connect_ and enter the target domain and Click Okay
 