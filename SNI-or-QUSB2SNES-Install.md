# WINDOWS 
### SNI
(PREFERRED APPLICATION)
- Download the latest from[ https://github.com/alttpo/sni/releases](https://github.com/alttpo/sni/releases) 
  - NOTE: Most common is the Windows-amd64.zip 
- Extract the .zip Launch the sni application

- For ease, Create a Shortcut
  - Right click on the sni.exe
  - Select "Show more options"
  - Create shortcut
  - Drag it to your desktop
---
### QUSB2SNES (Either this or SNI)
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
 
- Extract the .zip Launch the sni application
  - sni in the folder 

If you get a prompt (Apple cound not verify sni...), select Done
 - Open Settings from applications
 - Scroll to Privacy and Security. Look for “sni” was blocked and select “Open Anyways”
NOTE SNI will launch a terminal window unless it is set up as an app.
NOTE: It may work better if launched after opening RetroArch and loading the game.
In the taskbar there should be an icon

- Create SNI as an app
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
- Copy the sni executable to the MacOS folder
- Copy the files into the Resources folder
- I created my own icon.icns but you can do whatever

Now that sni.app copy it to your applications and you are done. 



