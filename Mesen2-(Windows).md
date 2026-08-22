# Mesen2 
This is an open source emulator.  

***
NOTE: Launch Order 

For best results here is the launch order that was tested.

1. Launch SNI
2. Open the Emulator 
3. Launch the game to the title screen
4. Enable the LUA Script
5. Launch the various tracker components (map, Items, timer)
    - These should all show connected 
6. Start the game
***
 - Download the latest [Mesen2 release](https://github.com/nesdev-org/MesenCE/releases)
   - For Windows (Mesen_<version>_Windows.zip 
   - <img width="897" height="286" alt="image" src="https://github.com/user-attachments/assets/77ddb41a-881d-459e-8d89-34ec7203f2e8" />
 - Extract the file and will see the Mesen App
   - <img width="782" height="228" alt="image" src="https://github.com/user-attachments/assets/391b4549-7a79-4688-83d2-baf25331ed14" />

 - Launch the app 
 
  
***
### SNI
Websocket Install
Download the latest from[ https://github.com/alttpo/sni/releases](https://github.com/alttpo/sni/releases)
 - NOTE: Most common is the Windows-amd64.zip
Extract the .zip
Launch the sni application

- <img width="600" height="63" alt="image" src="https://github.com/user-attachments/assets/b20c46d0-9329-4d90-92d3-592e5bad6874" />

In the taskbar there should be an icon
- <img width="257" height="93" alt="image" src="https://github.com/user-attachments/assets/c92a3130-aa2c-4386-a7ab-c58075f29132" />

For ease, Create a Shortcut 
 - Right click on the sni.exe
   - <img width="480" height="578" alt="image" src="https://github.com/user-attachments/assets/eb76065d-9b08-4798-b755-3443c2dabd2f" />
 - Select "Show more options"
   - Create shortcut
   - <img width="347" height="628" alt="image" src="https://github.com/user-attachments/assets/5753002b-77ba-44a1-b111-eccf41fdf379" />
   - Drag it to your desktop
     - <img width="158" height="195" alt="image" src="https://github.com/user-attachments/assets/9928f9f5-b41e-4078-9a14-1d479430600d" />

***
## LUA Script

Download the SNI Mesen2 LUA Script (This is needed for the emulator to connect to SNI)
- https://github.com/eclectic-sh/mesen2-lua-sni/tree/main
- https://github.com/eclectic-sh/mesen2-lua-sni/blob/main/MesenSniConnector.lua
 - Right click the link and save as
   - <img width="331" height="274" alt="image" src="https://github.com/user-attachments/assets/16363840-f78b-4bd2-a63a-c15ee7fc162a" />
 - Or Click on the link and look for the download raw link
   - <img width="124" height="86" alt="image" src="https://github.com/user-attachments/assets/393b68bd-c274-4c88-8550-bc11f879c305" />
***
## Launch Mesen
 - Load a Game
 - Select Debug -> Settings
   - <img width="190" height="427" alt="image" src="https://github.com/user-attachments/assets/9d0d04c2-d2dd-442c-9985-e51784a38303" />
 - Select Script Window in the left pane
   - Check the following
      - Allow access to I/O and OS functions
      - Allow network access
      - To make things easier, select the "Load the previous script" setting
   - <img width="627" height="429" alt="image" src="https://github.com/user-attachments/assets/b93a3766-730c-4c94-9628-edd161104b3d" />
 - Select Debug -> Script Window
   - <img width="312" height="552" alt="image" src="https://github.com/user-attachments/assets/b7c2f6f3-a016-4ffb-a5fc-5c2cbd3b6839" />
   - <img width="886" height="632" alt="image" src="https://github.com/user-attachments/assets/beb9cfac-6723-4954-a19f-d29e8badb29a" />
   - Select File-> Open
   - Browse to the MesenSniConnector.lua that was previously downloaded (Note: SNI should be running before this step)
     - <img width="1008" height="477" alt="image" src="https://github.com/user-attachments/assets/9dcdedad-755a-45e9-acfe-b3790f80c9cf" />
     - <img width="418" height="102" alt="image" src="https://github.com/user-attachments/assets/2673f815-1aa3-4d96-ba53-9ecad3fe1331" />

 - A few tweaks
   - Open Settings -> Preferences
    - <img width="174" height="440" alt="image" src="https://github.com/user-attachments/assets/ec97d6e7-0135-4cbe-9bc5-b278f588c874" />
   - Set the Allow input when in background setting
    - <img width="280" height="35" alt="image" src="https://github.com/user-attachments/assets/beb63dfe-e6bb-4d9a-8521-8b556c74b10f" />
   - <img width="616" height="531" alt="image" src="https://github.com/user-attachments/assets/0a3b4152-234c-4be7-a602-c8cf4bc9fc59" />
   - Set the Game Selection Screen
     - Open Settings -> Preference ->Advanced
     - <img width="482" height="76" alt="image" src="https://github.com/user-attachments/assets/bc4b1155-da42-4130-8560-1b4b05ac9455" />

 - Map the Controller
   - Open Settings -> SNES -> Input
     - <img width="665" height="557" alt="image" src="https://github.com/user-attachments/assets/54f2089a-ca7d-45b7-8abb-909dd356bbb5" />
     - Select Setup
     - <img width="665" height="471" alt="image" src="https://github.com/user-attachments/assets/0f3f7786-8100-48f8-a447-c546f4e7dc02" />


***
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
