This guide will walk you through the steps needed to install the BDK (Blender Development Kit), a replacement/supplement to the Unreal Editor for many parts of the level design process.

# Prerequisites
* You must be on Windows 10 or later.
* Make sure to have at least **25GB** of free disk space on the drive that you will install the BDK to.
* Not required, but highly recommended to complete the [[Development Environment Installation]].

# Install the Custom Blender Build

1. Download and run the .msi installer file for the latest release version found [here](https://github.com/DarklightGames/bdk_addon/releases).

# Install the PSA_PSK Addon

1. Open Blender.

2. Open Preferences menu (Edit>Preferences or CTRL+,).

3. Navigate to the "Extensions" tab.

4. In the search bar type or copy/paste: Unreal PSK/PSA

5. Click install and move on to the next step.

# Install the BDK Addon

1. After following the above steps, return to the search bar in the Blender extensions menu.

2. Search: BDK Addon

3. Click install and move on to the next step.

# Configure Blender

1. Placeholder.

# Build the Asset Library

1. Open Blender preferences (Edit>Preferences or CTRL+,).

2. Navigate to the "Extensions" tab. 

3. Search BDK Addon.

4. Click the arrow to expand the options menu for the addon.

5. Under the preferences tab of the addon, click "Repositories", then click the + button and "Create Repository".

6. Click the folder icon in the pop-up that will appear and navigate to your Red Orchestra game folder, then click accept.

7. Name it "DarkestHourDev" or "DarkestHour", depending on whether or not you have the development environment installed from the prerequisites, then click OK.

8. Click "Packages", then click "Scan". The list will populate with all assets from your selected repository folder.

9. Click "Build Assets". This process will take some time, depending on your computer's CPU performance, on average about 10-20 minutes.

10. Once finished, your asset list should now show as "Up to date".

# Done!
Nice work, you're now ready to start mapping with the BDK!