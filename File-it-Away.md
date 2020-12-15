## [Presentation](https://www.youtube.com/watch?v=mmp804CEg8c&list=PL2CD91JF101MbMZm5aeARy8Ymhz8noo_s&index=1&ab_channel=JosephHennigarJr)  
  
### Discuss your original proposal and how it evolved to its present state.**  
My original proposal was:  
_To research how to implement or at least demonstrate the use of BB84 and/or Lattice Based Encryption. These protocols are not addressed in any course and something that could help base my capstone._  
  
However, taking this project on was difficult as I found many sources that told me how BB84 and Lattic Based Encryption worked but there was no clear way to implement them though. There are a few githubs I found helpful in understand the topic: [BB84-Simulation](https://github.com/stormmao/BB84-Simulation) and [bb84](https://github.com/aThorp96/bb84) they have wonderful code that shows off this quantum resistant algorithm. I had known that some manipulation would be needed but I had woefully underestimated the process of getting code to function together to achieve the goal I originally wanted 
  
Still needing a final project, I had to find another Quantum Resistant Encryption. Walk in AES, which has been told to be quantum resistances but until the Quantum Break we wont know but I'm going with it. Now it is very easy to encode something like a word document with Aes: `openssl aes-256-cbc -d -a -in someRandomName.enc -out very_important_file.txt` but part of my proposal was using a file share. Though I decided to take a similiar approach and encode a file system with AES.  
  
This is where my project stands now, I now have a partition file that is encoded with AES and uses luksFormat. Below demostrates the system architecture that I had wished to implement. 

**Provide a detailed diagram into your architecture that includes a graphical representation of your network, its components and services.**    

![MindMup](https://github.com/jhjrcyber/TechJournal/blob/master/Sec440/SecFinal/finalmup.pdf)  

### Describe the major components or features of the architecture  
In this Mindmup I have my alias name of Final_Storage protected by this Crypto Set up I have done for my project while keeping all other files still in the directory of the system. What this has done is created a system where the user are removed from the rest of the system but can still interact with the directories.   
  
### Lessons learned  
  **What did you encounter or learn that you have not been exposed to before?** 
    - Time and Knowledge (encounter): I had no idea what I was going to do for my final and I thought it would be easy for me to use encryption I had learned from my Capstone. Reality proved other wise  
    - Lvcreate (learn): I have never used this on a linux system before and getting to learn how to partition my own logical volume was a new experience  
    - Cryptsetup (learn): Once again these where new commands for me 
  
**What went right and what went wrong?**   
- **Right:**  
  - The Project worked I can mount and unmount the File System  
  - I can bring down the luks alias and the drive cannot be mounted (this is supposed to happen), and can be brought back up  
  
- **Wrong:**  
  - There are now a few partitions I can't take down because they are active and I don't know what they're interacting with  
  - I cannot mount just with alias name  
  - Originial Project 

**A list of the use case tests that will be used to demonstrate your project**  
1. Directory Drive is mounted to Is empty until Mounted when Lost+Found will be present  
2. Close the Cryptsetup up and try to mount drive to have it fail  
3. Open back up the Cryptsetup and have same results demostrated in one

## Demostration:  
  
### Video:  
[**Full Playlist**](https://youtube.com/playlist?list=PL2CD91JF101MbMZm5aeARy8Ymhz8noo_s)  
[**Part 1** ](https://www.youtube.com/watch?v=JUcgrocGjtE&list=PL2CD91JF101MbMZm5aeARy8Ymhz8noo_s&index=2&ab_channel=JosephHennigarJr)    
[**Part 2**](https://www.youtube.com/watch?v=iqDZpnq4LLI&list=PL2CD91JF101MbMZm5aeARy8Ymhz8noo_s&index=3&ab_channel=JosephHennigarJr)    
[**Part 3**](https://www.youtube.com/watch?v=dvRDG_Hilgs&list=PL2CD91JF101MbMZm5aeARy8Ymhz8noo_s&index=4&ab_channel=JosephHennigarJr)    
  
### Deliverable Images:  
**Part 1:**  
![Case 1](https://github.com/jhjrcyber/TechJournal/blob/master/Sec440/SecFinal/mount.PNG)  
  
**Part 2:**  
![Case 2](https://github.com/jhjrcyber/TechJournal/blob/master/Sec440/SecFinal/closed.PNG)  
  
**Part 3:**  
![Case 3](https://github.com/jhjrcyber/TechJournal/blob/master/Sec440/SecFinal/andopen.PNG)  
    
## Documentation:  
  
_Disclaimer:_  
_Almost all of the commands below are done under sudo privileges_  
 
### Creating Volume  
`lvcreate -L249G -n FinalShare ubuntu-vg`  
**Notes:**  
  - -L is how large you want this to be  
  - FinalShare is the name of the volume I created (throughout this project it changes because of mistakes)  
  - ubuntu-vg is the name of my volume group to find yours or the one you can use type the command `vgdisplay`  
  
![display](https://github.com/jhjrcyber/TechJournal/blob/master/Sec440/SecFinal/Vgdisplay.PNG)  

### Cleaning the Volume  
`shred -v --iterations=1 /dev/ubuntu-vg/FinalShare`  
  
If you have never used the shred command before it is used to securly delete data permenatly. However, it does have a slow process time so using the 246 Gigabyte example it took my system 15 minutes give or take. You can use the -v flag for verbose to see the progress  
![shredder](https://github.com/jhjrcyber/TechJournal/blob/master/Sec440/SecFinal/Shredding.PNG)  
  
### Encryption with LUKS  
`cryptsetup luksFormat /dev/ubuntu-vg/FinalShare`  
If you are using a previous version of cryptsetup it is equivalent to using:  
`cryptsetup --type luks2 --cipher aes-xts-plain64 --hash sha256 --iter-time 2000 --key-size 256 --pbkdf argon2i --sector-size 512 --use-urandom --verify-passphrase luksFormat /dev/ubuntu-vg/FinalShare`  
The default for cryptsetup is actually aes-xts-plain64 for the purposes of this project is a success.  
  
**What is LUKS**  
Linux Unified Key Setup is a disk encryption that facilitates compatibility among distribution and provides secure management of multiple user passwords.  
  
![luks](https://github.com/jhjrcyber/TechJournal/blob/master/Sec440/SecFinal/Format.PNG)  
  
### Mapping the Way  
`cryptosetup luksOpen /dev/ubuntu-vg/FinalShare enc_encrypted_storage`  
  
This is openning the volume to a device using deivce mapper, and we can now use regular block device set up.   
**Note**  
You can name enc_encrypted_storage whatever you like it's your logical volume alias 
  
### Create a filesystem  
`mkfs.ext4 /dev/mapper/enc_encrpyted_storage`  
  
![](https://github.com/jhjrcyber/TechJournal/blob/master/Sec440/SecFinal/make%20file%20share.PNG)  

**Editting Files**  
`vi/nano /etc/crypttab`  
add `enc_encrypted_storage /dev/ubuntu-vg/EncryptedStorage none noauto`   
SAVE  
  
This line permanently enables the EncryptedStorage volume assignment to the enc_encrypted_storage  
  
![tab](https://github.com/jhjrcyber/TechJournal/blob/master/Sec440/SecFinal/crypttab.PNG)  
  
`vi/nano /etc/fstab`
add `/dev/mapper/enc_encrypted_stoarge /encrypted_storage ext4 noauto,defaults 1 2`  
  
![faster than light](https://github.com/jhjrcyber/TechJournal/blob/master/Sec440/SecFinal/redirect.PNG)  
  
### Mount it  
mount /encrypted_storage  
  
If that doesn't work make a directory and mount it there  
  
![mount](https://github.com/jhjrcyber/TechJournal/blob/master/Sec440/SecFinal/mount.PNG)