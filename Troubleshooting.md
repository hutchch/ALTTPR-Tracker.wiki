# Troubleshooting

:rotating_light: **A WEBSOCKET PROGRAM IS REQUIRED!! EITHER SNI OR QUSB2SNES ** :rotating_light:

_NOTE: This is not an all inclusive troubleshooting guide.  I am a single person I can only do so much._ 

## LAUNCH ORDER: 
With almost all trackers, it is best to launch the software in the proper order
1. Launch SNI or QUSB2SNES (One of these Programs are Required!)
2. Open the Emulator 
3. Launch the game to the title screen
4. Launch the various tracker components (map, Items, timer) (Should show "Connected")
5. Start the game

### GAME PAUSING:
Retroarch pausing may affect the timer functions.  
In Settings under User Interface and turn off the pause content settings as shown below.
<img width="601" height="205" alt="image" src="https://github.com/user-attachments/assets/62981035-4d66-4e07-a258-10e0d79ba942" />


***

### Tracker is not connecting

Example 1:

To troubleshoot, open the websocket interface from the taskbar.  This will provide further information..
In this example the Websocket is showing 2 Applications connected (ItemTracker and Map), but RetroArch is not running. 
 
<img width="326" height="173" alt="image" src="https://github.com/user-attachments/assets/682fc993-feb7-4a8d-8d83-344aa29e3076" />

Solution Launch The Emulator

Example 2:
- QUSB2SNES or SNI are not running.  
- Solution Run the software.

Example 3:
“I have tried the above solutions without success”  
- Close the applications.  
  - Ensure SNI/QUSB2SNES are not running
- Quit RetroArch
- Close the Tracker
- Launch in order 
  - Launch QUSB2SNES or SNI
  - Open the Emulator (RetroArch) 
  - Launch the game to the title screen (Ensure using the proper Cores for the websocket
    - QUSB2SNES = BSNES-Mercury Balanced or Performance (SNES9x works but deprecated)
    - SNI = BSNES-Mercury Balanced or Performance
  - Launch the various tracker components (map, Items, timer)

Example 4:
Bizhawk LUA shows the following

<img width="627" height="341" alt="image" src="https://github.com/user-attachments/assets/6d9ed01f-b92f-45bb-9db3-4f17b4cfa80d" />

 - SNI application is not launched.  
 - Reload SNI

Example 5:
“Nothing works”
Uninstall the QUSB2SNES or SNI.  Reinstall.  

***
Please ask questions in Discord, do not bother streamers on while they are live 

[!["Join the Discord"](https://cdn.prod.website-files.com/6257adef93867e50d84d30e2/62fddf0fde45a8baedcc7ee5_847541504914fd33810e70a0ea73177e%20(2)-1.png)](https://discord.gg/7WCjMehmyZ)   For questions, additional help, or announcements join the [Discord](https://discord.gg/7WCjMehmyZ)
***