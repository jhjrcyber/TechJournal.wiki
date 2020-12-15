## Presentation:  
  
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
**Part 1:**  
**Part 2:**  
**Part 3:**  
  
### Deliverable Images:  
**Part 1:**  
**Part 2:**  
**Part 3:**  
  
## Documentation:  
