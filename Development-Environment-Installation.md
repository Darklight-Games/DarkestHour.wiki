This guide will walk you through the steps needed to install the development environment on your Windows machine.

Follow each step carefully!

# Prerequisites
This guide assumes that you already have [Red Orchestra: Ostfront 41-45](http://store.steampowered.com/app/1200/) installed on your system.

# Install Red Orchestra SDK #

1. Open Steam.
2. Select **Library**, then **Tools**.
3. Double-click **RedOrchestra SDK Beta** and install it.

# Environment Variables #

1. Open **System Information** by pressing *Windows + Pause*.
2. Select **Advanced system settings**.
3. Select **Environment Variables...**.
4. Under **User variables for <UserName>**, select **New**.
5. For **Variable name**, input `RODIR`
6. For **Variable value**, input the path to your Red Orchestra root directory (eg. `C:\Program Files (x86)\Steam\SteamApps\common\Red Orchestra`).
7. Select **OK**.

# Install Python#

1. Download and install the [Python 2.7.6](https://www.python.org/download/releases/2.7.6/) installer.
1. Open **System Information** by pressing *Windows + Pause*.
2. Select **Advanced system settings**.
3. Select **Environment Variables...**.
8. Under **System variables**, double click the variable **Path**.
10. For **Variable value**, append the path to your Python directory (eg. `;C:\Python27`)
7. Select **OK**.

# Install Git for Windows #

1. Download and run the [Git for Windows](http://msysgit.github.io/) installer.
2. During the installation, check **Use Git from the Windows Command Prompt** when prompted.

# Clone Source Code Repository #

1. Open a *Command Window* by pressing *Windows + R*, typing `cmd`, and selecting **OK**.
2. Enter the following commands:

```
cd %RODIR%
git clone https://github.com/DarklightGames/DarkestHour.git tmp
xcopy tmp . /e /h /y
rmdir /s /q tmp
```

# Checkout Asset Repository #

To checkout the asset repository, you must have [[TortoiseSVN installed with command-line client tools|Install TortoiseSVN]]

1. Open a *Command Window* by pressing *Windows + R*, typing `cmd`, and selecting **OK**.
2. Enter the following commands:

```
cd %RODIR%
rmdir DarkestHourDev /s /q
mkdir DarkestHourDev
svn checkout https://darklightgames.unfuddle.com/svn/darklightgames_darkesthour/trunk DarkestHourDev
```

Due to large file sizes, checking out the asset repository can take some time.

If an error occurs during checkout, run the following commands to continue the checkout process:

```
svn cleanup DarkestHourDev
svn update DarkestHourDev
```

# Create Shortcuts #

## Game ##

1. Navigate to your desktop.
2. Right-click the desktop.
3. Select **New**>**Shortcut**.
4. For **Type location for item**, input `"%RODIR%\System\RedOrchestra.exe" -mod=DarkestHourDev`.
5. Select **Next**.
6. For **Type a name for this shortcut:**, input `DarkestHourDev`.
7. Select **Finish**.
8. Right-click the newly created shortcut.
9. Select **Properties**.
10. Select **Change Icon...**.
11. For **Look for icons in this file:**, input `%RODIR%\DarkestHourDev\Help\DHIcon1.ico`
12. Select **OK**.
13. Select **Apply**.

## Editor ##

1. Navigate to your desktop.
2. Right-click the desktop.
3. Select **New**>**Shortcut**.
4. For **Type location for item**, input `"%RODIR%\System\ROEd.exe" -mod=DarkestHourDev -nogamma`.
5. Select **Next**.
6. For **Type a name for this shortcut:**, input `DarkestHourDev Editor`.
7. Select **Finish**.

# Install & Configure WOTgreal #

[[WOTgreal Configuration]]

# Modify `steam_appid.txt` #

In order to join `DarkestHourDev` multi-player games, you must modify `steam_appid.txt`.

1. Open `<RODIR>\System\steam_appid.txt`.
2. Replace `1210` with `1280` and save the file.