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

Should have a folder structure similar to this:
- <img width="544" height="525" alt="image" src="https://github.com/user-attachments/assets/c088d317-1ce3-4852-a65d-ac0f03ab3497" />

Launch the EmuHawk.exe

Disable a couple of setting:
- Under Config → Customize
  - Uncheck “Pause when menu activated“
  - Check “Accept background input” → Check “From controller only”
- <img width="400" height="449" alt="image" src="https://github.com/user-attachments/assets/c32e33f0-1c2b-4d38-a12c-ffedaeb9f918" />


***

There are 2 methods that can be used for auto tracking:
### LUA Connector Method

Download the latest from[ https://github.com/alttpo/sni/releases](https://github.com/alttpo/sni/releases)
 NOTE: Most common is the Windows-amd64.zip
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

Launch BizHawk, (EmuHawk.exe) → Tools → Lua Console
- <img width="665" height="242" alt="image" src="https://github.com/user-attachments/assets/4c873e0d-66f8-497a-acb3-dd91553bea74" />
- A window will appear similar to this:
  - <img width="725" height="344" alt="image" src="https://github.com/user-attachments/assets/18461358-2bdf-4dad-a4fe-d85c5d709e9d" />
- From here open the SNI folder, and look for the Lua folder
- <img width="580" height="271" alt="image" src="https://github.com/user-attachments/assets/1dd3b55c-7c28-4cc3-b4c7-8a202a9837c4" />
- Look for the Connector.lua file
  - <img width="552" height="135" alt="image" src="https://github.com/user-attachments/assets/28d89a27-536e-4ff1-811b-c13a9730f589" />
- Drag that into the Lua Console.
  - <img width="781" height="243" alt="image" src="https://github.com/user-attachments/assets/8bafccb3-03fa-49f5-a045-1d4adc269c01" />
Bizhawk is now setup.


***
### NWA-Support Method (Alternative)

NOTE: There have been crashes associated with the nwa-support.dll - This is nothing I can do nor troubleshoot.  I don’t own this code. The LUA connection is the preferred method.

Download the “nwa-support.dll” from this site:

[Releases · Skarsnik/Bizhawk-nwa-tool](https://github.com/Skarsnik/Bizhawk-nwa-tool/releases)
 - <img width="746" height="248" alt="image" src="https://github.com/user-attachments/assets/a308b318-76cb-4062-b2b6-53754b77a666" />
 - Select “Save as” and save it in the “ExternalTools” in the BizHawk folder.  Below is an example:
 - <img width="650" height="102" alt="image" src="https://github.com/user-attachments/assets/afbf02fb-d5b8-4966-86fa-df18c8a5ea9f" />
 - There may be a security warning that prevents the .dll from downloading.  You may see a warning on the download as shown below:
  - <img width="576" height="213" alt="image" src="https://github.com/user-attachments/assets/dffcd401-808b-4a0c-a57f-42c937490274" />
  - Select the … on the file you are downloading, and select “Keep”
  - <img width="539" height="243" alt="image" src="https://github.com/user-attachments/assets/38c3d532-8b14-42fc-9cfe-56dc0e8cb717" />
  - It may open another dialog as shown below.  Next to the Delete, there is another elispse, select it and there will be a “Keep anyway” option 
  - <img width="584" height="695" alt="image" src="https://github.com/user-attachments/assets/a8850dc9-2d56-4654-97d4-d08d15a15a29" />
- If the security is blocking the file, you will see something similar to this in the ExternalTools directory.  The above steps need to be followed. 
 - <img width="757" height="185" alt="image" src="https://github.com/user-attachments/assets/0fc288a6-ca06-4c72-b67e-9fa718c2790c" />
- If the file downloads successfully it should look like this:
 - <img width="762" height="195" alt="image" src="https://github.com/user-attachments/assets/16e447b1-4b1c-4522-8861-75432a3f758b" />

Now launch SNI
- <img width="1269" height="195" alt="image" src="https://github.com/user-attachments/assets/f7eda253-a579-424b-aa63-e8d10aae2063" />

Next Configure BizHawk External Tools
 - Launch BizHawk, (EmuHawk.exe), and select Tools → External Tool → NWATool
 - <img width="743" height="697" alt="image" src="https://github.com/user-attachments/assets/e883716d-de75-4cbe-8620-91eb74b7a692" />
 - A popup will appear, select “Yes”
 - <img width="559" height="223" alt="image" src="https://github.com/user-attachments/assets/68617a9f-bec4-4b00-a7cc-8c23b6967b85" />
 - If successful, another window will open like below:
  - <img width="359" height="378" alt="image" src="https://github.com/user-attachments/assets/89fb603e-8089-4c93-9d9b-78a5fa40e1fc" />

SNI Should connect and a Client will appear in that window.  This can be verified by selecting the SNI on the toolbar, Selecting Devices, and BizHawk should appear.

***
 For questions or announcements join the [Discord](https://discord.gg/7WCjMehmyZ)
***


[!["Buy Me A Coffee"](https://www.buymeacoffee.com/assets/img/custom_images/orange_img.png)](https://www.buymeacoffee.com/hutch755) 

All work done is on my own time to help get more players in the community.  Donations are not expected, but always appreciated. Thank you for your support. 