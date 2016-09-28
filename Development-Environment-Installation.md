This guide will walk you through the steps needed to install the development environment on your Windows machine.

# Prerequisites
* You must have [Steam](http://store.steampowered.com) and [Red Orchestra: Ostfront 41-45](http://store.steampowered.com/app/1200/) installed on your system.
* Make sure to have at least **8GB** of free disk space on the drive that Steam is installed on.

# Install Red Orchestra SDK

1. Open Steam.
2. Select **Library**, then **Tools**.
3. Double-click **RedOrchestra SDK Beta** and install it.

# Install Python 2.7#
We use Python to supplement our various build processes.

1. Download and the [Python 2.7.12](https://www.python.org/ftp/python/2.7.12/python-2.7.12.amd64.msi) installer.
1. During the installation, set **Add python.exe to Path** to **Will be installed on local drive** when prompted.

# Install Git for Windows #

1. Download and run the [Git for Windows](http://msysgit.github.io/) installer.
2. During the installation, check **Use Git from the Windows Command Prompt** when prompted.

# Install Git LFS (Large File Storage)
1. Follow the instructions posted on [Installing Git Large File Storage](https://help.github.com/articles/installing-git-large-file-storage/)

# Clone Repository #

1. Open a *Command Window* by pressing <kbd>⌘</kbd>, typing `cmd`, then pressing <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>Enter</kbd>.
2. Enter the following commands, hitting <kbd>Enter</kbd> after each line:

> NOTE: Replace `<RODIR>` with the path to your Red Orchestra directory (eg. `C:\Program Files (x86)\Steam\SteamApps\common\Red Orchestra`)

```
cd "<RODIR>"
git clone https://github.com/DarklightGames/DarkestHour.git tmp
xcopy tmp . /e /h /y
rmdir /s /q tmp
```

# Modify `steam_appid.txt` #
In order to join `DarkestHourDev` multi-player games, you must modify `steam_appid.txt`.

1. Open `<RODIR>\System\steam_appid.txt`.
2. Replace `1210` with `1280` and save the file.

# Done!
Nice work! You're now ready to work with DarkestHourDev! Have a read on how to launch the game and the editor.