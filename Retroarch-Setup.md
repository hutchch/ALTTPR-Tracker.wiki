NOTE: Launch Order 

For best results here is the launch order that was tested.

1. Launch SNI or QUSB2SNES
2. Open the Emulator 
3. Launch the game to the title screen
4. Launch the various tracker components (map, Items, timer)
    - These should all show connected 
5. Start the game


***

# RetroArch Download and Install 
Download Retroarch https://www.retroarch.com/

Click on the DOWNLOAD tab

Scroll down and find the Installer (64bit)
- <img width="340" height="1171" alt="image" src="https://github.com/user-attachments/assets/b110e32c-6a58-440c-98a3-1232c5b1cd1f" />
- Save The installer
- Run the installation
  - <img width="612" height="475" alt="image" src="https://github.com/user-attachments/assets/e21bd978-28e3-4e41-bf38-8bc123e8d733" />
- Select the location to install  (Default is fine)
  - <img width="607" height="472" alt="image" src="https://github.com/user-attachments/assets/abd2b62d-0eb4-4bf6-87c8-09dfcdb143ab" />
- Check the box to install Directx 9.0
  - <img width="621" height="471" alt="image" src="https://github.com/user-attachments/assets/190cf30a-4846-49a8-8d2d-fccb6abf6a2c" />
- Accept the Agreement
  - <img width="612" height="467" alt="image" src="https://github.com/user-attachments/assets/6b8740f5-a811-49e5-b76b-651a4f0b3767" />
- Remove this garbage 
  - <img width="612" height="476" alt="image" src="https://github.com/user-attachments/assets/f24447a0-11b9-4031-87b7-6e02474389a6" />
- Proceed with the install. 
- The install is complete

***

## SETUP:

Select Settings:
- <img width="960" height="667" alt="image" src="https://github.com/user-attachments/assets/251d9998-a051-47a9-b285-1acb0f4446ae" />
- In Settings under “User Interface”  turn off the pause content settings as shown below.
  - <img width="865" height="277" alt="image" src="https://github.com/user-attachments/assets/a51f9ece-2645-4310-a24c-db4bdd0f2461" />
- Next set your Game Directory - Scroll down to file browser
  - <img width="890" height="382" alt="image" src="https://github.com/user-attachments/assets/79add4f4-ca1a-475a-89f4-078cc78f60ef" />
  - Select the start directory.  For convenience I created a folder called Games in the root of the C: This is where all games are downloaded to.
    - <img width="950" height="205" alt="image" src="https://github.com/user-attachments/assets/d489eeab-f652-437e-b830-7343cca4d3f7" />

- Setup the network. (Settings -> Network)
  - <img width="932" height="362" alt="image" src="https://github.com/user-attachments/assets/8a34cc6f-0af9-4c74-b2da-d540272dce5d" />
  - Scroll to the bottom, and set the Network Commands to ON
    - <img width="930" height="635" alt="image" src="https://github.com/user-attachments/assets/f44b4d02-50c3-4558-90dc-8ecb0fbf8e1b" />

- Install the Core 
  - Navigate to the Main Menu, and Select Load Core
  - <img width="942" height="162" alt="image" src="https://github.com/user-attachments/assets/b49d2a88-5788-4660-8cc0-7445c36402f3" />
  - Select Download a core
    - Search for SNES and look for the “bsnes-mercury Balanced” or “bsnes-mercury Performance” Core
    - <img width="875" height="631" alt="image" src="https://github.com/user-attachments/assets/e5531f22-4e3a-4515-b21f-6f78038da02a" />

***

Websocket Install
SNI or QUSB2SNES
The requirement is an emulator that supports LUA bridge or websocket access. - EmoTracker has it built in.  

### SNI
Download the latest from[ https://github.com/alttpo/sni/releases](https://github.com/alttpo/sni/releases)
 NOTE: Most common is the Windows-amd64.zip
Extract the .zip
Launch the sni application

- <img width="600" height="63" alt="image" src="https://github.com/user-attachments/assets/b20c46d0-9329-4d90-92d3-592e5bad6874" />

In the taskbar there should be an icon
- <img width="257" height="93" alt="image" src="https://github.com/user-attachments/assets/c92a3130-aa2c-4386-a7ab-c58075f29132" />

When RetroArch is running it will show under the devices
- <img width="604" height="246" alt="image" src="https://github.com/user-attachments/assets/0fa7e5ee-435b-4cfa-8e48-6cf9a8305b3e" />

For ease, Create a Shortcut 
 - Right click on the sni.exe
   - <img width="480" height="578" alt="image" src="https://github.com/user-attachments/assets/eb76065d-9b08-4798-b755-3443c2dabd2f" />
 - Select "Show more options"
   - Create shortcut
   - <img width="347" height="628" alt="image" src="https://github.com/user-attachments/assets/5753002b-77ba-44a1-b111-eccf41fdf379" />
   - Drag it to your desktop
     - <img width="158" height="195" alt="image" src="https://github.com/user-attachments/assets/9928f9f5-b41e-4078-9a14-1d479430600d" />


### QUSB2SNES (Either this or SNI)

Install QUSB2NES as per[ https://skarsnik.github.io/QUsb2snes/](https://skarsnik.github.io/QUsb2snes/)

Windows may require Microsoft Visual C++ redistributable from Microsoft. 

- <img width="601" height="295" alt="image" src="https://github.com/user-attachments/assets/3f90ad04-5a11-43c1-a37a-7073977915de" />

Search for Look for something similar to the link below to install it. 
- <img width="609" height="64" alt="image" src="https://github.com/user-attachments/assets/03467438-8139-4cfa-9968-f06d079fc62c" />

After launch the toolbar will have a QUSB2SNES Icon.  
- <img width="606" height="224" alt="image" src="https://github.com/user-attachments/assets/45fd9a96-58b9-4aad-84cd-8880897d88cf" />

Windows will look like this when launched Select RetroArch:
- <img width="367" height="400" alt="image" src="https://github.com/user-attachments/assets/3eb6aa2a-f74b-43e8-a2eb-73a2bf5ee8bf" />

For ease, Create a Shortcut 
 - Right click on the qusb2snes 
   - <img width="320" height="92" alt="image" src="https://github.com/user-attachments/assets/3cca9462-6739-477b-aa60-8f97c3aa8f47" />
   - <img width="480" height="578" alt="image" src="https://github.com/user-attachments/assets/eb76065d-9b08-4798-b755-3443c2dabd2f" />
 - Select "Show more options"
   - Create shortcut
   - <img width="347" height="628" alt="image" src="https://github.com/user-attachments/assets/5753002b-77ba-44a1-b111-eccf41fdf379" />
   - Drag it to your desktop
      - <img width="181" height="175" alt="image" src="https://github.com/user-attachments/assets/91e10678-f7f7-40ef-865e-a05bc896b1df" />

## Tracker Install:
Download the Hutch-ALTTPR Tracker from[ https://github.com/hutchch/ALTTPR-Tracker/releases](https://github.com/hutchch/ALTTPR-Tracker/releases)
- <img width="598" height="483" alt="image" src="https://github.com/user-attachments/assets/a3aa5d17-cc8e-40e7-b128-b96f06132811" />

Select the Hutch-ALTTPR-Tracker-Win-(version).zip version
Extract the .zip and run the setup file.
Select either option
 NOTE: Anyone option will require administrator privileges.

- <img width="484" height="381" alt="image" src="https://github.com/user-attachments/assets/985bf971-4467-40ee-abba-cf94c9e6c454" />

Select the destination folder:
- <img width="483" height="379" alt="image" src="https://github.com/user-attachments/assets/4d3f7f17-e4b6-4f86-8203-d88589e42d03" />

Complete the setup
- <img width="487" height="380" alt="image" src="https://github.com/user-attachments/assets/f9764f1a-8924-4bdd-bd3c-4f0930405233" />

UPGRADE 
To upgrade versions, proceed exactly the same as the install.
NOTE about Windows:

The following may popup during install or upgrade:


Select "Run Anyways" to upgrade.
- <img width="406" height="372" alt="image" src="https://github.com/user-attachments/assets/ced3f101-2a04-4cc8-83d0-0e253010d47a" />

The publisher certificate is an expensive purchase, and this is meant as a tool to help others.
All the code is available in the main repository.


***
 For questions or announcements join the [Discord](https://discord.gg/7WCjMehmyZ)
***


[!["Buy Me A Coffee"](https://www.buymeacoffee.com/assets/img/custom_images/orange_img.png)](https://www.buymeacoffee.com/hutch755) 

All work done is on my own time to help get more players in the community.  Donations are not expected, but always appreciated. Thank you for your support. 
