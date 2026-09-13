# WINDOWS 
### SNI
(PREFERRED APPLICATION)
- Download the latest from[ https://github.com/alttpo/sni/releases](https://github.com/alttpo/sni/releases) NOTE: Most common is the Windows-amd64.zip 
- Extract the .zip Launch the sni application

- For ease, Create a Shortcut
  - Right click on the sni.exe
  - Select "Show more options"
  - Create shortcut
  - Drag it to your desktop
---
### QUSB2SNES (Either this or SNI)
- Install QUSB2NES as per[ https://skarsnik.github.io/QUsb2snes/](https://skarsnik.github.io/QUsb2snes/)
- Windows may require Microsoft Visual C++ redistributable from Microsoft. After launch the toolbar will have a QUSB2SNES Icon.

- For ease, Create a Shortcut
  - Right click on the sni.exe
  - Select "Show more options"
  - Create shortcut
  - Drag it to your desktop


---
# MacOS
### SNI
(PREFERRED APPLICATION)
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