# Mesen 
This is an open source emulator.  I could not get the background input to work properly, but didn't spend a lot of time on it. 
Need to map the controller inputs as well 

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
SDL2 is required.  
 - For simplicity, use Homebrew
  - [Homebrew Installation](https://brew.sh/) Follow the directions listed
 - Next Install sdl2 
  - ```brew install sdl2```
 - <img width="741" height="176" alt="image" src="https://github.com/user-attachments/assets/c1313327-fc17-48e2-9408-b39a4dec72bc" />
 - Verify 
  - ```sdl2-config --version```
NOTE: If you see this, SDL is not installed:

<img width="484" height="351" alt="image" src="https://github.com/user-attachments/assets/23da795e-e850-4455-bc0a-d34d4e5e0b52" />

***
 - Download the latest [Mesen2 release](https://github.com/nesdev-org/MesenCE/releases)
   - For Mac Either Silicon or Intel 
   - <img width="908" height="392" alt="image" src="https://github.com/user-attachments/assets/f1f67acd-1e42-4f6a-becd-796cedbf1943" />
 - Extract the file and will see the Mesen App
   - <img width="129" height="223" alt="image" src="https://github.com/user-attachments/assets/25197a8d-275f-4f43-80a5-ea2b0c33f8e9" />
 - Drag and drop this to the Applications folder 
   - <img width="830" height="45" alt="image" src="https://github.com/user-attachments/assets/1f71a229-edcf-4973-842c-1de2ea41ed39" />
 - Launch the app 
    - If you get this warning 
      - <img width="252" height="262" alt="image" src="https://github.com/user-attachments/assets/b5ca112b-d016-44f7-a9e4-e3b5c597e982" />
        - Press Done
      - Got to Settings Privacy & Security and Open Anyways
        - <img width="717" height="679" alt="image" src="https://github.com/user-attachments/assets/0638ad6c-1f77-49a9-800c-d14f9b840001" />
      - Select Open Anyways
        - <img width="251" height="341" alt="image" src="https://github.com/user-attachments/assets/9a51a035-11f8-49fd-a6aa-4585dd9440f3" />
      - Enter credentials 
        - <img width="256" height="331" alt="image" src="https://github.com/user-attachments/assets/20bbb22c-8dbc-473e-af82-b7d7ea9f0edd" />
    - Relaunch
  
***
## SNI

Download SNI 
https://github.com/alttpo/sni/releases 
 - For Mac Look for the file sni-<version>-darwin-universal.tar.gz
 - For Windows look for the file sni-<version>-windows-amd64.zip

Extract the compressed file. 
 - For Mac the launch the sni executable
   - <img width="702" height="75" alt="image" src="https://github.com/user-attachments/assets/45dc6c23-fe8e-4033-8f71-8da610d96ed1" />
   - If you get this warning 
      - <img width="257" height="264" alt="image" src="https://github.com/user-attachments/assets/ea8f917a-8048-4e9d-8f7a-b2d1c6f07bf3" />
    - Press Ok
    - Got to Settings Privacy & Security and Open Anyways
      - <img width="703" height="499" alt="image" src="https://github.com/user-attachments/assets/ce5a29be-ecdb-4fa6-a6ee-d4756e963b44" />
    - Select Open Anyways
    - Enter credentials 
    - Relaunch
  - There will be an icon on the taskbar 
   - <img width="343" height="245" alt="image" src="https://github.com/user-attachments/assets/1d89d6a7-0173-47f4-b835-14dbcbd3678a" />
   - Also since it is not an app, it will launch a window 
    - <img width="661" height="395" alt="image" src="https://github.com/user-attachments/assets/a36117e8-1445-487f-bb4e-d61d436be8bf" />

***
### Create SNI as an app
  - Create a folder called SNI.app on your desktop
  - Inside the folder, created the following folders Contents, MacOS, Resources
  - create a file called info.plist at the root of the Contents folder
   - Using a file editor past the following:

```
 <?xml version="1.0" encoding="UTF-8" standalone="no"?><plist version="1.0">
  <dict>
    <key>CFBundleDisplayName</key>
    <string>SNI</string>
    <key>CFBundleExecutable</key>
    <string>SNI</string>
    <key>CFBundleIconFile</key>
    <string>icon.icns</string>
</dict>
</plist>
```
 - <img width="657" height="210" alt="image" src="https://github.com/user-attachments/assets/0cf18a85-7bef-4db5-9d93-3b37f5efbd15" />
 - Copy the sni executable to the MacOS folder
 - Copy the files into the Resources folder
 - <img width="488" height="396" alt="image" src="https://github.com/user-attachments/assets/53da6687-6b94-49b3-a367-143879672739" />
 - I created my own icon.icns but you can do whatever 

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
   - <img width="597" height="397" alt="image" src="https://github.com/user-attachments/assets/0305d09c-c41b-4987-ab4a-43a37f9f3573" />
   - Select File-> Open
   - Browse to the MesenSniConnector.lua that was previously downloaded (Note: SNI should be running before this step)
     - <img width="833" height="146" alt="image" src="https://github.com/user-attachments/assets/e7f3f457-9fc9-445b-95bf-d0e31b34db51" />
     - <img width="418" height="102" alt="image" src="https://github.com/user-attachments/assets/2673f815-1aa3-4d96-ba53-9ecad3fe1331" />
 - A few tweaks
   - Open Settings -> Preferences
    - <img width="174" height="440" alt="image" src="https://github.com/user-attachments/assets/ec97d6e7-0135-4cbe-9bc5-b278f588c874" />
   - Set the Allow input when in background setting
    - <img width="280" height="35" alt="image" src="https://github.com/user-attachments/assets/beb63dfe-e6bb-4d9a-8521-8b556c74b10f" />
   - <img width="616" height="531" alt="image" src="https://github.com/user-attachments/assets/0a3b4152-234c-4be7-a602-c8cf4bc9fc59" />

***

## Tracker Install:
Download the Hutch-ALTTPR Tracker from[ https://github.com/hutchch/ALTTPR-Tracker/releases](https://github.com/hutchch/ALTTPR-Tracker/releases)
- <img width="598" height="483" alt="image" src="https://github.com/user-attachments/assets/a3aa5d17-cc8e-40e7-b128-b96f06132811" />
- Launch the .dmg file
  - Drag the application to the Applications folder
  - <img width="521" height="362" alt="image" src="https://github.com/user-attachments/assets/1ade191a-8672-4fe6-a459-01ed85e911c8" />

***


***
 For questions or announcements join the [Discord](https://discord.gg/7WCjMehmyZ)
***


[!["Buy Me A Coffee"](https://www.buymeacoffee.com/assets/img/custom_images/orange_img.png)](https://www.buymeacoffee.com/hutch755) 

All work done is on my own time to help get more players in the community.  Donations are not expected, but always appreciated. Thank you for your support. 
