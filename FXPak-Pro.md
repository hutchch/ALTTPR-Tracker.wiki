Setup:
Ensure the Micro SDCard is FAT32 formatted. 
- Most come preformatted with ExFAT
- <img width="410" height="311" alt="image" src="https://github.com/user-attachments/assets/252077ec-6f93-4a6b-b36d-77bf0bdb53b6" />

To Format:
There are several ways to accomplish the same thing.  Here is one, that is fairly quick and easy
NOTE: Ensure you have the correct drive letter that is associated with the SDCard - My instance it is "D:"
1. Open a Command Prompt
2. Type format /Q /FS:FAT32 D:
  - The /Q is Quick, /FS is the filesystem Type and D" is the drive letter. 
  - <img width="942" height="452" alt="image" src="https://github.com/user-attachments/assets/40fb50cb-741f-4ca6-a258-24df5aa17363" />
  
***
### FIRMWARE UPDATE

Copy the Download the latest firmware from [Project 22SNES](https://sd2snes.de/blog/downloads)
- Extract the .zip and copy the sd2snes to the root of the sdcard
  - <img width="1092" height="320" alt="image" src="https://github.com/user-attachments/assets/66d7715f-5a50-411f-b815-277989364274" />

***
### SETUP
1. Create a new folder in the root directory of the micro SD card (NOT in the sd2snes folder). 
  - Call it whatever you like; roms, games, etc. This is where you will put your ROM files. 
  - Instead of one ROM folder, I like to put multiple folders that are titled after the genre so that my games are more neatly sorted. (Action, Adventure, Puzzle, RPG, and so on.)
2. Put your micro SD card in the slot on the FXPAK Pro and go! 

If you're running into issues running any games, make sure you check the Incompatibility List under the Resources section. If you're still having issues, [please read the FAQ on the official page for the FXPAK Pro](https://sd2snes.de/blog/faq).