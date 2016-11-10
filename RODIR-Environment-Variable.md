To make life simpler and to save time, it is recommended that each developer store their Red Orchestra directory as an [environment variable](https://en.wikipedia.org/wiki/Environment_variable#Windows), `RODIR`, on their Windows machine.

# Locating your Red Orchestra folder
To locate your Red Orchestra folder, simply do the following:

1. Open Steam.
2. Navigate to **Games** from **Library**.
3. Right click **Red Orchestra: Ostfront 41-45**.
4. Select the **Local Files** tab.
5. Click **Browse Local Files...**.

An [explorer](https://en.wikipedia.org/wiki/File_Explorer) window will be opened to your Red Orchestra folder (eg. `C:\Program Files (x86)\Steam\steamapps\common\Red Orchestra`).

# Create `RODIR` Environment Variable

Now that you have located your Red Orchestra folder, perform the following steps:

1. Press <kbd>⌘</kbd>+<kbd>Pause</kbd>.
2. Click **Advanced System Settings**.
3. From the **Advanced** tab, click **Environment Variables...**.
4. Under the **User variables for <User Name>** group, press **New...**.
5. For **Variable name**, input `RODIR`.
6. For **Variable value**, input the full path to your Red Orchestra directory (eg. `C:\Program Files (x86)\Steam\steamapps\common\Red Orchestra`).
7. Click **OK**.

You now have an environment variable called `RODIR`. This allows you to substitute the literal path (eg. `C:\Program Files (x86)\Steam\steamapps\common\Red Orchestra`) with `%RODIR%` on the command-line [and other places](https://en.wikipedia.org/wiki/Environment_variable#Use_and_display).