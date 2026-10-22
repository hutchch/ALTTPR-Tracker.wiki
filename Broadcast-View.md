# Broadcast View
The Broadcast View is a compact, streaming-friendly window that mirrors the state of the main Item Tracker. It is launched on demand from the Item Tracker window and is intended for use as an OBS overlay, so it supports a true transparent background, a custom image background, and visual effects when items are collected.


<img width="634" height="757" alt="image" src="https://github.com/user-attachments/assets/77be73a0-18cc-4f3e-a81c-99bfeb2d8880" />


Broadcast is launched from the left broadcast button on the bottom of the item tracker. 
<img width="53" height="47" alt="image" src="https://github.com/user-attachments/assets/2ab7b12c-5bd2-47e9-85eb-293a1f9d200e" />

<img width="621" height="36" alt="image" src="https://github.com/user-attachments/assets/2086ac30-156b-4df8-ab01-6b8d31aa5460" />

### Layout
The body is a flex column. The top region is the broadcast container
(items + dungeons), and a sticky bottom bar holds the Settings button.

The view has some customizable options.  
<img width="597" height="1055" alt="image" src="https://github.com/user-attachments/assets/a5ff8819-8834-490e-bdc6-6cc125a65920" />


### MAIN BACKGROUND
The background supports several options. 
NOTE: Switching from transparent back to another background may require the broadcast view to be relaunched.
* Choose Image - This option allows an image to be used.  
  - <img width="489" height="217" alt="image" src="https://github.com/user-attachments/assets/707ec98f-00ac-4425-9e78-c48f463ce109" />
  - Format — The picker accepts image/*, so anything the browser can render works: PNG, JPG, GIF, WebP, BMP, SVG. Animated GIFs and WebPs animate as expected.
  - Aspect ratio — No restrictions. The CSS uses background-size: cover with background-position: center, so the image fills the window and crops anything that doesn't fit. The window's natural aspect is roughly 520×245 (~2.1:1). A wider-than-2.1:1 image gets cropped on the sides; a narrower image gets cropped top/bottom. For best results, crop to that aspect before uploading.
  - Transparency — Allowed, but the body falls back to #000 underneath an image, so transparent regions show black, not the desktop or chroma key. If you specifically want the OBS use case where parts of the layout are transparent, use the Transparent background option instead — that goes through the BrowserWindow's transparent mode and lets the desktop show through
  - Persistence — Once stored, the image survives app restarts and window recreations because it lives in localStorage. Clearing it (Settings → Clear) wipes it and reverts to black.

### ITEM BACKGROUND
* Item fill feature
When enabled, every item / bottle / right-column slot fills its background with a chosen color whenever the item's state goes from 0 to >0. The icon stays on top via z-index. Settings live under the "Item Background" section of the popup:
 - Item Fill (checkbox) — master toggle.
 - Fill Color — green / blue / purple / custom. The custom option pairs with a native <input type="color"> color picker.
 - Fill Effect — none / falling / starburst.
* Effects
Although these effects are simple, it adds a bit of flair to the view.  Effects are applied as classes added at the moment the slot transitions into the filled state. Each is a one-shot CSS animation:
 - No Effect (fx-edges) — a radial-gradient mask reveals the fill from the edges inward. Driven by a registered custom property (@property --edges-reveal) animated from 80% to 0%, so the percentage interpolates smoothly. 1.0s ease-in.
 - Falling (fx-falling) — fill slides down from above via translateY(-100%) → translateY(0). 0.6s ease-out.
 - Starburst (fx-fade) — uniform opacity fade-in from 0 to 0.7. 0.9s ease-out.

### VIEW STYLE
* <img width="247" height="59" alt="image" src="https://github.com/user-attachments/assets/9bef4e21-8bd9-4faf-936b-c86ff50ce077" />
* Modern: 
  * <img width="510" height="232" alt="image" src="https://github.com/user-attachments/assets/1924df94-06a2-4a12-b05f-a10c54f38cbc" />
* Classic:
  * <img width="361" height="231" alt="image" src="https://github.com/user-attachments/assets/dab5fb04-2bc5-46a1-9d34-ac54fc5c461e" />


### ITEM ANIMATION 
Feature was introduced in v1.1.13
 - Random mode will cycle animations (v1.1.16)
 - <img width="421" height="428" alt="image" src="https://github.com/user-attachments/assets/5e89bf69-4e32-46e6-ac86-0317fa8deec5" />
 - Each animation now can have its own set of colors
   - To set the color, Select the Animation
     - <img width="338" height="76" alt="image" src="https://github.com/user-attachments/assets/f0a59e04-90ef-4648-ae7f-a5536d5547a2" />
   - The Color Theme will Say which animation the color is set for
     - <img width="367" height="131" alt="image" src="https://github.com/user-attachments/assets/9a26fd42-e89a-42f3-8746-1a1efd12a607" />
     - <img width="368" height="136" alt="image" src="https://github.com/user-attachments/assets/60013a28-a997-4f2c-9550-9c9b0af53389" />

 - When an Item is found (Excluding bombs), the following will occur:
  - Broadcast View fades out
  - Item spins and grows to window height then shrinks back into place with a slot bounce. 
  - The Item name is shown on the bottom  
  - <img width="479" height="252" alt="image" src="https://github.com/user-attachments/assets/37948942-e4d8-4aad-96ad-ed94d3268ae5" />
  - <img width="510" height="247" alt="image" src="https://github.com/user-attachments/assets/cf7a6aa3-33f9-4f69-a81d-43ba3bd3a970" />

  _NOTE: This is just an image.  It is a full animation that I can't show on GitHub_

- Dungeon cycling
  - Feature was introduced in v1.1.21
  - This is a view that will show the current dungeon key, items, and boss
  - <img width="315" height="71" alt="image" src="https://img.ge/i/kqlrl63.png" />
  - <img width="500" height="234" alt="image" src="https://img.ge/i/rzYdS11.png" />
  - <img width="500" height="234" alt="image" src="https://img.ge/ib/IhJ8R93.png" />

 
### DUNGEON BACKGROUNDS
 - <img width="290" height="199" alt="image" src="https://github.com/user-attachments/assets/212b14d6-783c-4c5c-96e4-0505525a92cf" />
 - Dungeon completion coloring can be toggled on and off
 - Box around the dungeon can be toggled on and off.
 - Dungeon Items Collected but the Dungeon Boss hasn't been defeated
   - The outside box will change colors based on the "All Chests Collected" setting 
   - <img width="59" height="86" alt="image" src="https://github.com/user-attachments/assets/382f0815-cdfa-4013-99f9-e83717b4eba4" />
 - Dungeon Items Collected and the Dungeon Boss defeated
   - The outside box will change colors based on the "Dungeon Complete" setting  
   - The dungeon box will fill based on the "Dungeon Complete" setting 
   - <img width="59" height="85" alt="image" src="https://github.com/user-attachments/assets/f1fedcee-e225-41f9-aa2c-05b44c91a693" />
 - Dungeon Boss defeated but all Items have not been collected
   - The outside box will change colors based on the "Dungeon Complete" setting 
   - <img width="57" height="89" alt="image" src="https://github.com/user-attachments/assets/2861fe2d-9f4e-45af-879b-5d30e9e72d68" />

### DUNGEON ITEMS
 - <img width="263" height="75" alt="image" src="https://github.com/user-attachments/assets/9286c34e-7bc0-4dda-ab3d-55f6bf98a480" />
 - User can chose to remove items from the Broadcast view.  
   - Uncheck the items to hide them

### GO MODE SOUND
Feature was introduced in v1.1.13
 - <img width="207" height="95" alt="image" src="https://github.com/user-attachments/assets/608a516b-583a-4896-b75d-5d19eee684a3" />
 - This feature was introduced to add a custom sound when Go Mode is entered
   - It will not fire if "Go Mode Feeling" is selected
 - Will support sounds that a standard browser will play.  Recommend a 1-10 second .mp3, or .wav soundclip
 - This was moved to the Item Sounds iv v1.1.18 (See image below)

### ITEM SOUNDS
 - New with v1.1.14 option for Item Sounds
 - <img width="280" height="40" alt="image" src="https://github.com/user-attachments/assets/e8150c9c-fe44-4094-ac32-456f95efa63a" />
 - Each Item can have a sound added to it
 - Multiple sound profiles (v1.1.18)
 - <img width="477" height="1408" alt="image" src="https://github.com/user-attachments/assets/71497d59-92f1-43ff-bbdf-0cfd378ed8e0" />
