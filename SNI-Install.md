# WINDOWS 
### SNI
(PREFERRED APPLICATION)
- Download the latest from[ https://github.com/alttpo/sni/releases](https://github.com/alttpo/sni/releases) 
  - NOTE: Most common is the Windows-amd64.zip 
  - <a target="_blank" href="https://img.ge/en/PgrXmH8HISH8x2v"><img  src="https://img.ge/i/9XtoZ61.png" alt="image.png"/></a>
- Extract the .zip Launch the sni application

When launched, there will be an icon in your task menu. 

- For ease, Create a Shortcut
  - Right click on the sni.exe
  - Select "Show more options"
  - Create shortcut
  - Drag it to your desktop
  - <a target="_blank" href="https://img.ge/en/TqafBFSnXrdHrVO"><img  src="https://img.ge/i/0iHnN5.png" alt="image.png"/></a>

---
### QUSB2SNES 
NOTE: Although this will work, it will disconnect and reconnect over and over.  This is due to the dungeon prize autotracking and some of the dungeon reads from the game.  SNI is the officially supported websocket. 
This is an Alternative to SNI (Either use QUSB2SNES or SNI not both at once)
- Install QUSB2NES as per[ https://skarsnik.github.io/QUsb2snes/](https://skarsnik.github.io/QUsb2snes/)
- Windows may require Microsoft Visual C++ redistributable from Microsoft.
  - <a target="_blank" href="https://img.ge/en/oa8ZVwpvPiUDKYK"><img  src="https://img.ge/i/8Li4s77.png" alt="image.png"/></a>
- After Installing launch the toolbar will have a QUSB2SNES Icon.
  - Search for Look for something similar to "Microsoft Visual C++ redistributable" and install it
- After launch the toolbar will have a QUSB2SNES Icon.  
  - <a target="_blank" href="https://img.ge/en/qwgeOl7JM4TX9VU"><img  src="https://img.ge/i/kDFu050.png" alt="image.png"/></a>
- You may get a popup like this:
  - <a target="_blank" href="https://img.ge/en/ZF5gKG5ovaDSFCn"><img  src="https://img.ge/i/fGYN787.png" alt="image.png"/></a>
- For ease, Create a Shortcut
  - Right click on the sni.exe
  - Select "Show more options"
  - Create shortcut
  - Drag it to your desktop
  - <a target="_blank" href="https://img.ge/en/Z4Vppxqs7tSQx72"><img  src="https://img.ge/i/TGlTA7.png" alt="image.png"/></a>

---
# MacOS
### SNI
(PREFERRED APPLICATION)
- Download the latest from[ https://github.com/alttpo/sni/releases](https://github.com/alttpo/sni/releases) 
  - NOTE: darwin-universal.tar.gz is the one for macOS
  - <a target="_blank" href="https://img.ge/en/PgrXmH8HISH8x2v"><img  src="https://img.ge/i/9XtoZ61.png" alt="image.png"/></a>
 
- Extract the .zip Launch the sni application
  - sni in the folder 

If you get a prompt (Apple cound not verify sni...), select Done
 - <a target="_blank" href="https://img.ge/en/ioBtFASXCTG0kJb"><img  src="https://img.ge/i/Ffq9w18.png" alt="image.png"/></a>
 - Open Settings from applications
  - <a target="_blank" href="https://img.ge/en/Pt6E8Z7h5g0Ohb5"><img  src="https://img.ge/i/gXeXK50.png" alt="image.png"/></a>
 - Scroll to Privacy and Security. Look for “sni” was blocked and select “Open Anyways”
  - <a target="_blank" href="https://img.ge/en/6VsWEtughBuGnQ4"><img  src="https://img.ge/i/lS2Ze74.png" alt="image.png"/></a>
NOTE SNI will launch a terminal window unless it is set up as an app.
NOTE: It may work better if launched after opening RetroArch and loading the game.

In the taskbar there should be an icon
- <a target="_blank" href="https://img.ge/en/BYNqSkj5dKGVt3o"><img  src="https://img.ge/i/s4D7b13.png" alt="image.png"/></a>

- Create SNI as an app
  - Create a folder called SNI.app on your desktop
  - Inside the SNI.app folder, created another folder called Contents
    - Inside Contents, create 2 more folders called MacOS and Resources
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
- Copy the sni executable to the MacOS folder
- Copy the files into the Resources folder
- I created my own icon.icns but you can do whatever

Now that sni.app copy it to your applications and you are done. 
Here is what the folder structure should look like for the SNI.app
<a target="_blank" href="https://img.ge/en/LZd6cNF49E0jhwX"><img  src="https://img.ge/i/TMwFW12.png" alt="image.png"/></a>

### QUSB2SNES 
This is an Alternative to SNI (Either use QUSB2SNES or SNI not both at once)
- Install QUSB2NES as per[ https://skarsnik.github.io/QUsb2snes/](https://skarsnik.github.io/QUsb2snes/)