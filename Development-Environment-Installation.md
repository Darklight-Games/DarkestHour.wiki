This guide will walk you through the steps needed to install the development environment on your Windows machine.

## Follow each step carefully! Do exactly what it says, otherwise you'll be sorry

# Prerequisites
* This guide assumes that you already have [Red Orchestra: Ostfront 41-45](http://store.steampowered.com/app/1200/) installed on your system.
* Make sure to have at least **8GB** of free disk space on the drive that Steam is installed on.

# Install Red Orchestra SDK

1. Open Steam.
2. Select **Library**, then **Tools**.
3. Double-click **RedOrchestra SDK Beta** and install it.

# Install Python #
We use Python to supplement our build process.

1. Download and install the [Python 2.7.6](https://www.python.org/download/releases/2.7.6/) installer.
1. Open **System Information** by pressing <kbd>⌘</kbd>+<kbd>Pause</kbd>.
1. Select **Advanced system settings**.
1. Select **Environment Variables...**.
1. Under **System variables**, double click the variable **Path**. *Be extremely careful now, make sure you append, which means add to the end of the current path.  Perhaps copy your entire path and paste to a notepad, so if you mess up it is easy to restore.*
1. For **Variable value**, append the path to your Python directory (eg. `;C:\Python27`)
1. Select **OK**.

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