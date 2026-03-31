# Guide: Granting Root Access to Updater (KernelSU Next)

This guide explains how to manually grant Superuser permissions to the **Updater** (`com.artisan.updater`) app. This is required to enable advanced features like **Vulkan Rendering** and **Boot Sound** settings on ArtisanROM.

---

## Step-by-Step Instructions

### 1. Open KernelSU Next Manager
Locate and open the **KernelSU Next** app from your home screen. Ensure the home screen shows the status as **Working**.

![KernelSU Home](https://github.com/ArtisanROM/ArtisanROM/blob/sixteen/wiki-res/ksu_home.jpg?raw=true)

### 2. Access the Superuser Tab
Tap the **Superuser icon** (the shield with a person profile) in the bottom navigation bar.

### 3. Locate the Updater App
By default, system apps might be hidden. 
1. Tap the **three dots (menu)** in the top right corner.
2. Select **Show system apps**.
3. Use the search icon at the top and type `Updater`.

![Superuser List](https://github.com/ArtisanROM/ArtisanROM/blob/sixteen/wiki-res/ksu_list.jpg?raw=true)

### 4. Enable Superuser Toggle
Find the entry for **Updater** (`com.artisan.updater`). 
* Tap on the app name to open its **App Profile**.
* Switch the **Superuser** toggle to **ON**.

![App Profile](https://github.com/ArtisanROM/ArtisanROM/blob/sixteen/wiki-res/ksu_profile.jpg?raw=true)
![App Profile1](https://github.com/ArtisanROM/ArtisanROM/blob/sixteen/wiki-res/ksu_profile1.jpg?raw=true)

### 5. Confirm in the Updater App
Switch back to the **Updater** app. When the "Root Access Required" dialog appears, simply tap:
> **"I gave root permissions"**

![Updater Confirmation](https://github.com/ArtisanROM/ArtisanROM/blob/sixteen/wiki-res/updater_root_msg.jpg?raw=true)

The app will immediately verify the status and grant you access to the **ArtisanROM Settings** menu.

---

## Troubleshooting

* **App still shows the prompt:** Double-check that the toggle in KernelSU Next is actually blue/enabled.
* **Updater not appearing in list:** Ensure you have selected **Show system apps** in the KernelSU menu, as the ArtisanROM Updater is integrated into the system.
* **Settings not saving:** If toggles like Vulkan Rendering don't stay on the position you put them in, ensure your KernelSU version is up to date (v3.1.0-legacy or newer).