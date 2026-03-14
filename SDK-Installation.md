# Prerequisites
* You must be a Windows user, as the SDK is only available on the Windows platform.
* You must have [Steam](http://store.steampowered.com) and [Red Orchestra: Ostfront 41-45](http://store.steampowered.com/app/1200/) installed on your system.
* You must have the [[RODIR Environment Variable]] defined on your machine.

# Installation
1. Open Steam.
2. Navigate to **Tools** from **Library**.
3. Double-click **Red Orchestra SDK Beta**.
4. Click **Next**.

The SDK will then install. Once it has been installed, continue to the next section.

# Create Shortcut
To launch the SDK for Darkest Hour (or any mod of Red Orchestra), you will need to create a shortcut to the Red Orchestra SDK and supply some special parameters so that it knows it is editing Darkest Hour and not Red Orchestra.

1. In Windows Explorer, navigate to the Red Orchestra System directory (`%RODIR%/System`).
2. Right-click `DHEdLive.bat`,  select **Send To**, then **Desktop**.
3. Navigate to your Desktop (<kbd>⌘</kbd>+<kbd>D</kbd>).
4. Right-click the newly created shortcut (**DHEdLive.bat - Shortcut**), then select **Properties**.
7. Select the **General** tab.
6. Rename the shortcut to `DarkestHour SDK`.
5. Select the **Shortcut** tab.
6. Under **Target**, input `cmd /c "%RODIR%\System\DHEdLive.bat"`
8. Click **OK**.
9. You can right-click the shortcut again and select "Pin to Start Menu" or "Pin to Taskbar" for easy access.

> If you want to create a shortcut for the development version of the game (`DarkestHourDev`), simply follow the process above but use `DHEd.bat` instead.

# All done!
You now have a shortcut to open the Darkest Hour SDK! Now that you're all set up, learn how to get started creating levels by reading the [[Leveling Introduction]].