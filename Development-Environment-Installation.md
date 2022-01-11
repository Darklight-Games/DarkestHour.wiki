This guide will walk you through the steps needed to install the development environment on your Windows machine.

# Prerequisites
* You must be on a Windows OS (eg. Window 7, 8, 10 etc.)
* You must have added the [[RODIR Environment Variable]].
* You must have completed the [[SDK Installation]].
* Make sure to have at least **16GB** of free disk space on the drive that Steam is installed on.

# Install Python 3.5.4
We use Python to supplement our various build processes.

1. Download and run the [Python 3.5.4](https://www.python.org/downloads/release/python-354/) installer.
1. During the installation, ensure that **Add Python to environment variables** is checked.

# Install Git #

1. Download and run the [Git for Windows](http://msysgit.github.io/) installer.
2. During the installation, check **Use Git from the Windows Command Prompt** when prompted.
3. [Install Git Large File Storage](https://help.github.com/articles/installing-git-large-file-storage/). (Modern versions of the Git installer will have this as a built-in option!)

# Clone Repository #

1. Open a *Command Window* in Administrator mode by pressing <kbd>⌘</kbd>, typing `cmd`, then pressing <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>Enter</kbd>.
2. Enter the following commands, hitting <kbd>Enter</kbd> after each line:

```
cd /d "%RODIR%"
git lfs install --skip-smudge
git clone https://github.com/DarklightGames/DarkestHour.git tmp
xcopy tmp . /e /h /y
rmdir /s /q tmp
git lfs pull
git lfs install --force
```

# Install SmartGit
1. Install the latest version of [SmartGit](http://www.syntevo.com/smartgit/)
2. When prompted to choose a license, select **Non-commercial use only (all features, but no support)**.
3. From the menu, select **Repository**<kbd>></kbd>**Add or Create...** or press <kbd>Ctrl</kbd>+<kbd>O</kbd>.
4. Enter the path to your Red Orchestra directory (`RODIR`) (eg. `C:/Program Files (x86)/Steam/steamapps/common/Red Orchestra`) and click **OK**.

# Done!
Nice work! You're now ready to work with DarkestHourDev! Now what?

* You can now run the development version of the game by running `%RODIR%/System/DarkestHourDev.bat`. Be aware that this batch file will *compile* the game's code files if necessary. Compilation can fail if there are errors in your code.
* You can run the development version of the SDK by running `%RODIR%/System/DHEd.bat`.