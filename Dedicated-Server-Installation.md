This guide will step you through the process of how to install a Darkest Hour: Europe '44-'45 server on your Windows or Linux machine.

## Install SteamCMD
To download the most up-to-date server files, you must have SteamCMD installed on your machine.

Click [here](https://developer.valvesoftware.com/wiki/SteamCMD#Downloading_SteamCMD) to get instructions on installing the latest version of SteamCMD.

## Download Server Files

Open a new command prompt (Windows) or Terminal window (Linux) and enter the following commands, being sure to replace values like `<STEAMCMD_DIR>` with the correct values for your machine.

    cd "<STEAMCMD_DIR>"
    steamcmd
    login "<STEAM_USERNAME>" "<STEAM_PASSWORD>"
    force_install_dir "<INSTALL_DIR>"
    app_update 223240 verify
    app_update 1290 verify
    quit

| Variable        | Description           |
| ------------- |:-------------:|
| `STEAMCMD_DIR`      | The directory where SteamCMD is installed (eg. `C:\steamcmd`) |
| `STEAM_USERNAME`      | Your Steam account username. This account must have [Red Orchestra: Ostfront](http://store.steampowered.com/app/1200) in it's library.
| `STEAM_PASSWORD`      | Your Steam account password
| `INSTALL_DIR` | The directory where you want your server to be installed (eg. `C:\RedOrchestraDedicatedServer`)

## Modify `steam_appid.txt`

Open `<INSTALL_DIR>\System\steam_appid.txt` and change the contents to:

    1280

## Done!
You're done! Easy, huh? Now that you have your dedicated server installed, let's show you [[how to launch your server|Launch-Dedicated-Server]].