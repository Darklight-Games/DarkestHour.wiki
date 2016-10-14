This guide assumes that you are a *community developer* looking to launch the editor for the live version of Darkest Hour: Europe '44-'45.

# Prerequisites
You must be a Windows user, as the editor is only available on the Windows platform.

# Installation
1. Open Steam.
2. Navigate to **Tools** from **Library**.
3. Double-click **Red Orchestra SDK Beta**.
4. Click **Next**.
The SDK will then install. Once it has been completed, you 

# Locating your Red Orchestra folder
To locate your Red Orchestra folder (commonly referred to as `RODIR` in this wiki), simply do the following:

1. Open Steam.
2. Navigate to **Games** from **Library**.
3. Right click **Red Orchestra: Ostfront 41-45**.
4. Select the **Local Files** tab.
5. Click **Browse Local Files...**.

An [explorer](https://en.wikipedia.org/wiki/File_Explorer) window will be opened to your Red Orchestra folder (`RODIR`).

# `RODIR` Environment Variable (optional)
To make life simpler and to save you time, it is useful to store this directory as an [environment variable](https://en.wikipedia.org/wiki/Environment_variable#Windows) on your Windows machine so that the directory can be referred to easily in the future.

To do this, perform the following steps:

1. Press <kbd>⌘</kbd>+<kbd>Pause</kbd>.
2. Click **Advanced System Settings**.
3. From the **Advanced** tab, click **Environment Variables...**.
4. Under the **User variables for <User Name>** group, press **New...**.
5. For **Variable name**, input `RODIR`.
6. For **Variable value**, input the full path to your Red Orchestra directory (eg. `C:\Program Files (x86)\Steam\steamapps\common\Red Orchestra`).
7. Click **OK**.

You now have an environment variable called `RODIR`. This allows you to substitute the literal path (eg. `C:\Program Files (x86)\Steam\steamapps\common\Red Orchestra`) with `%RODIR%` on the command-line [and other places](https://en.wikipedia.org/wiki/Environment_variable#Use_and_display).

# Create Shortcut
To launch the SDK for Darkest Hour (or any mod of Red Orchestra), you will need to create a shortcut to the Red Orchestra SDK and supply some special parameters so that it knows it is editing Darkest Hour and not Red Orchestra.

1. Open Steam.
2. 
2. Right-click your desktop and select **New**, then **Shortcut**.
3. Under **Type the location of the item**, input the following directory: `<RODIR>\System\ROEd.exe`
4. Click **Next**.