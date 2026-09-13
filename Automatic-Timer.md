The timer is an option for players to track time.  

Functionality is fairly simple. 

<img width="303" height="197" alt="image" src="https://github.com/user-attachments/assets/3db86580-b5aa-47bb-aef0-b892c62084cb" />

The timer supports negative time to count up if desired.

For Example, Set the time by -8 

<img width="619" height="163" alt="image" src="https://github.com/user-attachments/assets/3ec16c67-5d6d-4d66-bfe2-6245770dd2d6" />

Minutes will work as well 

<img width="610" height="162" alt="image" src="https://github.com/user-attachments/assets/1b8b19fa-5dd0-41b5-b4ab-4f6ebf77b260" />

Once connected, the timer will start when the game starts. 

<img width="147" height="83" alt="image" src="https://github.com/user-attachments/assets/7bb0bd7d-6837-4c75-b552-ecce3c20ca9f" />

NOTE:
It is a bit difficult to capture every possible scenario when to pause the game, but pausing will work from any menu.  It will start during game play.  The timer is programmed to stop once the Triforce room is entered.  This is completing the game. 


### AutoStart:

**The timer can be paused when the game is in a menu.**  This is done by pressing the pause button. 

### Pause in a Menu:

PAUSE ONLY WORKS IN A MENU!!

<img width="626" height="374" alt="image" src="https://github.com/user-attachments/assets/dc079b25-7e73-4070-b5c2-ab251d312ded" />

Exiting that menu, the timer will automatically start.

<img width="624" height="375" alt="image" src="https://github.com/user-attachments/assets/1f5c1870-69c8-4c12-bc2f-0bc73f234215" />

PAUSE ONLY WORKS IN A MENU!!

***
### Customization
Change the number color from settings on the timer, or on the launch window
  - Launch Window
    - <img width="362" height="115" alt="image" src="https://github.com/user-attachments/assets/367a120d-acc8-4250-8c9d-a69419684b4e" />
  - Timer Settings
    - <img width="268" height="73" alt="image" src="https://github.com/user-attachments/assets/0842d9bf-3dd3-4397-a7ea-35cdd3ce34f7" />
The timer font can be changed
  - Feature added in v1.1.18
  - <img width="224" height="347" alt="image" src="https://github.com/user-attachments/assets/b98bb548-6de7-49c1-b119-70eeff511ff8" />
Can hide the hundredth's 
  - Feature added in v1.1.18
  - <img width="182" height="50" alt="image" src="https://github.com/user-attachments/assets/ace3c43a-1854-45ea-9757-b027e28d4029" />
Background is fairly basic
  - Change from the settings or the launch window as shown above
  - <img width="259" height="42" alt="image" src="https://github.com/user-attachments/assets/a8947f93-d0c7-4525-969a-7e06b2f5ea60" />


***
### The Workings:
Prior to v1.1.18, the timer was using the network time from the host computer using date.now().  With v1.1.18, the timer was changed to be within a frame, as equvilant to the LiveSplit timer.

- The timer uses a broadcast channel to stay in sync with the other components and read the game ROM from QUSB2SNES or SNI
- The function performance.now().
  - Introduced in v1.1.18
  - Counts from a fixed origin and cant jump
  - Accuracy to within 1 frame. 
    - This is constistant with LiveSplit 
- The function Date.now()
  - This was prior to v1.1.18 and ultimately replaced by performance.now()
  - This relies on the computer time and can be influenced by NTP (Network Time Protocol) corrections.
  - The computer will adjust time based on NTP updates.
  - Could be a fractions of a second off during a time update
- Polling the game for SRAM memory reads
  - v1.1.18 introduced some optimizations.
    - Game is polled at 60ms and one extra 1-byte SNES read every other byte until it starts
    - the polling backed off to 500 ms once it is running
  - Prior to v1.1.18
    - The game was polled at 250 ms until it starts
    - The start time difference could be upto 1 second off
    - The polling backed off to 500 ms once it is running
- The timer is setup to watch for GameMode.  
  - It will start when the game sends gamemode "0x07, 0x09, or 0x0B". 
  - It will stop when the Triforce room is entered and the game sends gamemode "0x19"

The following are known game modes:
*   0x00, // Startup / boot
*   0x01, // File select init
*   0x02, // Copy / erase file select
*   0x03, // Intro / title sequence
*   0x04, // Title screen
*   0x05, // File select
*   0x06, // Agahnim intro cutscene
*   0x07  // Dungeon Mode
*   0x08, // Opening sequence
*   0x09  // Overworld Mode
*   0x0A, // Special transition
*   0x0B  // Overworld Mode (special overworld)
*   0x0C, // Game over
*   0x0D, // Boss death
*   0x0E, // Item get screen
*   0x0F, // Attract mode / demo
*   0x10, // Credits
*   0x11, // Mode transition
*   0x12, // Mode transition
*   0x13, // Mode transition
*   0x14, // Inventory screen
*   0x15, // Mode transition
*   0x16, // Save and quit
*   0x17, // Pause screen
*   0x18, // Death sequence
*   0x19, // Triforce room 
*   0x1A, // Victory
*   0x1B, // Game ending / select spawn

