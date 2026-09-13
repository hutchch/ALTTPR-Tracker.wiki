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

Download bizhawk https://github.com/TASEmulators/BizHawk/releases 

Extract the .zip file.  
- <a target="_blank" href="https://img.ge/en/irI0iM4tBTMyzAN"><img  src="https://img.ge/i/TBUPd42.png" alt="image.png"/></a>

Launch the EmuHawk.exe

Disable a couple of setting:
- Under Config → Customize
  - Uncheck “Pause when menu activated“
  - Check “Accept background input” → Check “From controller only”
  - <a target="_blank" href="https://img.ge/en/qNnWKoKOnXcluzy"><img  src="https://img.ge/i/fimMS71.png" alt="image.png"/></a>
***

There are 2 methods that can be used for auto tracking:
### LUA Connector Method

Download the latest from[ https://github.com/alttpo/sni/releases](https://github.com/alttpo/sni/releases)
- NOTE: Most common is the Windows-amd64.zip
- Extract the .zip
- Launch the sni application

In the taskbar there should be an sni icon


Launch BizHawk, (EmuHawk.exe) → Tools → Lua Console
  - <a target="_blank" href="https://img.ge/en/V0zhbY3Scl5FNoS"><img  src="https://img.ge/i/umzKx20.png" alt="image.png"/></a>
- A window will appear 
  - <a target="_blank" href="https://img.ge/en/GdIMddVw0Bc4Cjl"><img  src="https://img.ge/i/BrSgC57.png" alt="image.png"/></a>
- From here open the SNI folder, and look for the Lua folder
  - <a target="_blank" href="https://img.ge/en/8oj8LhEYT10XYJU"><img  src="https://img.ge/i/7skgI9.png" alt="image.png"/></a>
- Look for the Connector.lua file
  - <a target="_blank" href="https://img.ge/en/wlpMLIf8cF0TsGK"><img  src="https://img.ge/i/n6aoQ68.png" alt="image.png"/></a>
- Drag that into the Lua Console.
  - <a target="_blank" href="https://img.ge/en/8OJKYrgFal9sAqJ"><img  src="https://img.ge/i/pcwTY35.png" alt="image.png"/></a>
Bizhawk is now setup. (The LUA script will need to be launched each time)


***
### NWA-Support Method (Alternative)

NOTE: There have been crashes associated with the nwa-support.dll - This is nothing I can do nor troubleshoot.  I don’t own this code. The LUA connection is the preferred method.

Download the “nwa-support.dll” from this site:

[Releases · Skarsnik/Bizhawk-nwa-tool](https://github.com/Skarsnik/Bizhawk-nwa-tool/releases)
 - Select “Save as” and save it in the “ExternalTools” in the BizHawk folder.  Below is an example:
 - There may be a security warning that prevents the .dll from downloading.  You may see a warning on the download as shown below:
  - Select the … on the file you are downloading, and select “Keep”
  - It may open another dialog as shown below.  Next to the Delete, there is another elispse, select it and there will be a “Keep anyway” option 
- If the security is blocking the file, you will see something similar to this in the ExternalTools directory.  The above steps need to be followed. 
- If the file downloads successfully it should look like this:

Now launch SNI

Next Configure BizHawk External Tools
 - Launch BizHawk, (EmuHawk.exe), and select Tools → External Tool → NWATool
 - A popup will appear, select “Yes”
 - If successful, another window will open like below:

SNI Should connect and a Client will appear in that window.  This can be verified by selecting the SNI on the toolbar, Selecting Devices, and BizHawk should appear.

***
 For questions or announcements join the [Discord](https://discord.gg/7WCjMehmyZ)
***


[!["Buy Me A Coffee"](https://www.buymeacoffee.com/assets/img/custom_images/orange_img.png)](https://www.buymeacoffee.com/hutch755) 

All work done is on my own time to help get more players in the community.  Donations are not expected, but always appreciated. Thank you for your support. 