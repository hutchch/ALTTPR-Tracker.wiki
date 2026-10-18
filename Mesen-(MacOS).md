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
 - Verify 
  - ```sdl2-config --version```
NOTE: If you get an error about SDL, SDL is not installed:


***
 - Download the latest [Mesen2 release](https://github.com/nesdev-org/MesenCE/releases)
   - For Mac Either Silicon or Intel 
 - Extract the file and will see the Mesen App
 - Drag and drop this to the Applications folder 
 - Launch the app 
    - If you get a privacy warning 
        - Press Done
      - Got to Settings Privacy & Security and Open Anyways
      - Select Open Anyways
      - Enter credentials 
    - Relaunch
  
***
### SNI Websocket Install 
SNI is the only websocket that supports Lua scripts Follow the SNI instructions

The requirement is an emulator that supports LUA bridge or websocket access. 
 - Install one of the following using these instructions [SNI/Qusb2SNES Install](https://github.com/hutchch/ALTTPR-Tracker/wiki/SNI-or-QUSB2SNES-Install)

***
## LUA Script

Download the SNI Mesen2 LUA Script (This is needed for the emulator to connect to SNI)
- https://github.com/eclectic-sh/mesen2-lua-sni/tree/main
- https://github.com/eclectic-sh/mesen2-lua-sni/blob/main/MesenSniConnector.lua
 - Right click the link and save as
   - Or Click on the link and look for the download raw link
***
## Launch Mesen
 - Load a Game
 - Select Debug -> Settings
 - Select Script Window in the left pane
   - Check the following
      - Allow access to I/O and OS functions
      - Allow network access
      - To make things easier, select the "Load the previous script" setting
 - Select Debug -> Script Window
   - Select File-> Open
   - Browse to the MesenSniConnector.lua that was previously downloaded (Note: SNI should be running before this step)

 - A few tweaks
   - Open Settings -> Preferences
   - Set the Allow input when in background setting
   - Set the Game Selection Screen
     - Open Settings -> Preference ->Advanced

 - Map the Controller
   - Open Settings -> SNES -> Input
     - Select Setup

***
 For questions or announcements join the [Discord](https://discord.gg/7WCjMehmyZ)
***


[!["Buy Me A Coffee"](https://www.buymeacoffee.com/assets/img/custom_images/orange_img.png)](https://www.buymeacoffee.com/hutch755) 

All work done is on my own time to help get more players in the community.  Donations are not expected, but always appreciated. Thank you for your support. 
