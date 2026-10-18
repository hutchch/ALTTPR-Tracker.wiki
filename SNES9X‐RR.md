**ATTENTION: SNES9x has multiple versions, only SNES9x-EMUNWA and SNES9x-RR will work.**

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

SNES9x will work with the SNES9x-rr with SNI

Download SNES9x-rr
https://github.com/gocha/snes9x-rr/releases
Right click and Extract All

Launch the executable - you may get the an error
- Select the More info option and run anyways

May need to install DirectX 
  - Follow the directions https://www.microsoft.com/en-us/download/details.aspx?id=35

### SNI Websocket Install 
- SNI is the only websocket that supports SNES9x-RR Follow the SNI instructions
- The requirement is an emulator that supports LUA bridge or websocket access. 
 - Install SNI using the following using these instructions [SNI Install](https://github.com/hutchch/ALTTPR-Tracker/wiki/SNI-or-QUSB2SNES-Install#sni)


******* NOTE: At this point a game can be launched ******

Setup LUA Scripting in SNES9x-rr
- Under File -> Lua Scripting
- A window will open
- Browse to the SNI folder
- Look for lua folder
- Select the Connector.lua file
- It will load 

## Tweaks 
- Unselect Pause When Inactive in the Emulation Settings
- Uncheck Bilinear Filtering in Display Settings

<a target="_blank" href="https://img.ge/en/mVMpJLN3MIC3w87"><img  src="https://img.ge/i/uhVuW17.png" alt="image.png"/></a>


***
 For questions or announcements join the [Discord](https://discord.gg/7WCjMehmyZ)
***


[!["Buy Me A Coffee"](https://www.buymeacoffee.com/assets/img/custom_images/orange_img.png)](https://www.buymeacoffee.com/hutch755) 

All work done is on my own time to help get more players in the community.  Donations are not expected, but always appreciated. Thank you for your support. 