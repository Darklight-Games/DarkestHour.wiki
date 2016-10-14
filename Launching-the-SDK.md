This guide assumes that you are a *community developer* looking to launch the editor for the live version of Darkest Hour: Europe '44-'45.

# Prerequisites
You must be a Windows user, as the SDK is only available on the Windows platform.

You must also have the [`RODIR` environment variable](https://github.com/DarklightGames/DarkestHour/wiki/RODIR-Environment-Variable) defined on your machine.

# Installation
1. Open Steam.
2. Navigate to **Tools** from **Library**.
3. Double-click **Red Orchestra SDK Beta**.
4. Click **Next**.

The SDK will then install. Once it has been completed, continue to the next section.

# Create Shortcut
To launch the SDK for Darkest Hour (or any mod of Red Orchestra), you will need to create a shortcut to the Red Orchestra SDK and supply some special parameters so that it knows it is editing Darkest Hour and not Red Orchestra.

1. In Windows Explorer, navigate to the `%RODIR%\System` directory.
2. Right-click `ROEd.exe`,  select **Send To**, then **Desktop**.
3. Navigate to your Desktop (<kbd>⌘</kbd>+<kbd>D</kbd>).
4. Right-click the newly created shortcut (**ROEd.exe - Shortcut**), then select **Properties**.
7. Select the **General** tab.
6. Rename the shortcut to `DarkestHour SDK`.
5. Select the **Shortcut** tab.
6. Under **Target**, input `%RODIR%\System\ROEd.exe" -mod=DarkestHour -nogamma`
8. Click **OK**.

You now have a shortcut to open the Darkest Hour SDK!

If you want to create a shortcut for any other mod (eg. `DarkestHourDev`), simply replace `DarkestHour` with the name of the mod you wish to create a shortcut for.