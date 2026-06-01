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
- <img width="436" height="159" alt="image" src="https://github.com/user-attachments/assets/5c7dc569-0011-4371-a097-f06cde29f082" />

Scroll down and find macOS 10.13 and later(Apple Silicon/Intel)
- <img width="254" height="653" alt="image" src="https://github.com/user-attachments/assets/771ad77e-0d1a-486a-82a6-8511fbe36dfa" />

Download the Universal 
- <img width="335" height="96" alt="image" src="https://github.com/user-attachments/assets/e8e15c8a-5108-44ce-888d-7affd210a4f3" />

Run the installation
- <img width="529" height="139" alt="image" src="https://github.com/user-attachments/assets/79ef93ba-9df9-4417-9f8f-6265af02b959" />
- Drag the App into the Applications Folder
- The install is complete


***

## SETUP:

Select Settings:

<img width="515" height="424" alt="image" src="https://github.com/user-attachments/assets/e8367b0a-2c52-4dee-8d84-ca8b6c2da146" />

In Settings under “User Interface”  turn off the pause content settings as shown below.

<img width="607" height="206" alt="image" src="https://github.com/user-attachments/assets/71447ebc-b453-42be-b296-075759b2be1b" />

Next set your Game Directory - Scroll down to file browser

<img width="547" height="404" alt="image" src="https://github.com/user-attachments/assets/4801badf-3ef1-45f9-9152-c6589f7be52e" />

Select the start directory.  For convenience I created a folder called Games in the root of the C: This is where all games are downloaded to.

<img width="615" height="109" alt="image" src="https://github.com/user-attachments/assets/b0b952e8-b2ba-417e-acff-e0a0a24282ba" />




- Setup the network.
<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/28016797-fc42-4d2b-8e9e-a449b44f5dc9" />

- Select Network
<img width="698" height="104" alt="image" src="https://github.com/user-attachments/assets/819b702c-d4b0-4ad4-b7a6-ba0907da3311" />

    - Scroll to the bottom, and set the Network Commands to ON
<img width="1576" height="224" alt="image" src="https://github.com/user-attachments/assets/9a4174e5-8dc4-49f4-b4b6-0d6d7f70ee69" />

- Install the Core 
  - Navigate to the Main Menu, and Select Load Core
<img width="1346" height="234" alt="image" src="https://github.com/user-attachments/assets/27ddceec-9e7b-47e5-b26d-24c64207cdfe" />

  - Search for SNES and look for the “bsnes-mercury Balanced” or “bsnes-mercury Performance” Core
<img width="1514" height="260" alt="image" src="https://github.com/user-attachments/assets/069574ec-53d8-417b-817a-86191f449101" />


***

Websocket Install
SNI or QUSB2SNES
The requirement is an emulator that supports LUA bridge or websocket access. - EmoTracker has it built in.  

### SNI
Download the latest from[ https://github.com/alttpo/sni/releases](https://github.com/alttpo/sni/releases)

Extract the .zip
Launch the sni application
- If you get a prompt as shown, select Done
  - <img width="574" height="422" alt="image" src="https://github.com/user-attachments/assets/9640353e-22db-4f08-a175-f43e5443453b" />
  - Open Settings from application
    - <img width="122" height="144" alt="image" src="https://github.com/user-attachments/assets/8fd17959-95ec-4a6e-8a96-d768026a82e8" />
    - Scroll to Privacy and Security.  Look for “sni” was blocked and select “Open Anyways” 
    - <img width="481" height="194" alt="image" src="https://github.com/user-attachments/assets/b1a11870-54c1-40c4-93be-c8d7a1b95673" />


- <img width="600" height="63" alt="image" src="https://github.com/user-attachments/assets/b20c46d0-9329-4d90-92d3-592e5bad6874" />
- it will launch a terminal window 
  - NOTE: It may work better if launched after opening RetroArch and loading the game.
  - <img width="666" height="394" alt="image" src="https://github.com/user-attachments/assets/2569250f-5469-47b2-a4e9-098b3e37ff6c" />

In the taskbar there should be an icon
- <img width="337" height="252" alt="image" src="https://github.com/user-attachments/assets/0f93b9be-23c0-475c-a854-84cf451ad530" />

When RetroArch is running it will show under the devices
- <img width="604" height="246" alt="image" src="https://github.com/user-attachments/assets/0fa7e5ee-435b-4cfa-8e48-6cf9a8305b3e" />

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

### QUSB2SNES (Either this or SNI)

Install QUSB2NES as per[ https://skarsnik.github.io/QUsb2snes/](https://skarsnik.github.io/QUsb2snes/)
- <img width="617" height="240" alt="image" src="https://github.com/user-attachments/assets/9b68447e-6462-4bda-ba07-031da193a27b" />


***

## Tracker Install:
Download the Hutch-ALTTPR Tracker from[ https://github.com/hutchch/ALTTPR-Tracker/releases](https://github.com/hutchch/ALTTPR-Tracker/releases)
- <img width="598" height="483" alt="image" src="https://github.com/user-attachments/assets/a3aa5d17-cc8e-40e7-b128-b96f06132811" />
- Launch the .dmg file
  - Drag the application to the Applications folder
  - <img width="521" height="362" alt="image" src="https://github.com/user-attachments/assets/1ade191a-8672-4fe6-a459-01ed85e911c8" />

***
 For questions or announcements join the [Discord](https://discord.gg/7WCjMehmyZ)
***

[!["Buy Me A Coffee"](https://www.buymeacoffee.com/assets/img/custom_images/orange_img.png)](https://www.buymeacoffee.com/hutch755) 

All work done is on my own time to help get more players in the community.  Donations are not expected, but always appreciated. Thank you for your support. 