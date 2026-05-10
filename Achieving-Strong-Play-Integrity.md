# How to get 3 ticks in Play Integrity
*By **wbao2612***
This guide works with all **OneUI ROMs**, including **ArtisanROM**. Iâ€™m not sure if it works on AOSP or not; if you face any problems, you can DM or tag me on Discord (wbao2612)
*Special thanks to **juanma** (Discord: juanjijija_op).*
## 1. Play Integrity:
### 1.1: Preparation
- A rooted phone (I'm using KernelSU).
- 5 modules, including:
 - Play Integrity Fix by chiteroman
 - Tricky Store
 - Tricky Addon Module
 - Zygisk Next
 - Yurikey Manager
**Note:** You can download all of these from GitHub.
### 1.2: Install modules in order:
**Zygisk Next** -> **Tricky Store** -> **Tricky Addon** -> **Play Integrity Fix** -> **Yurikey Manager**.
**Restart your phone after everything is installed.**
### 1.3: Setting up:
**Zygisk Next**: After restarting, open KernelSU, scroll down, and click on Zygisk Next. In Settings, change Denylist Policy from Disabled/Enforced to Unmount only. Then, tick "Use anonymous memory" and "Use Zygisk Next linker". Exit Zygisk Next and move to the next step.
**Play Integrity Fix**: Open the app and tick all available options in the menu. Click "Fetch" -> "Random", then select GitHub and let it run. Once finished, exit and move to the next step.
**Tricky Store**: Open Tricky Store, tap the three dots, and select the first option on the left (Select All). Tap the three dots again and select "Deselect Unnecessary". Tap them once more, select "Set Security Patch", then go to Advanced -> Get Security Patch Date -> Save. Finally, tap the Save button at the bottom right. Exit and proceed.
**Yurikey Manager**: Click the Play button (Run) and let it complete. Exit and restart your phone.
Once your phone has booted, install any **Play Integrity Checker** and run a test. If all 3 ticks are green, youâ€™ve succeeded! Otherwise, try performing all the steps again. If it still doesn't work, feel free to message me.
Video tutorial (EROM 2.6.1 with other kernel): https://drive.google.com/file/d/1qwDig8QPn3bL010YcEhukwgpXsQSDvhQ/view?usp=drivesdk