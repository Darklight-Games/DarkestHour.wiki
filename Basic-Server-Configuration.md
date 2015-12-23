This guide will step you through the process of configuring your newly setup Darkest Hour: Europe 44'-45' server.

## Editing the `DarkestHour.ini` file
Most configuration will be done by editing the `DarkestHour.ini` file which is located in `<INSTALL_DIR>\DarkestHour\System\` and should be done in a text editor such as notepad.  It is important to note before editing the config file to ensure the server is not running as it will prevent you from saving your edits as intended.  

## Enabling WebAdmin
After opening `DarkestHour.ini` find `[UWeb.WebServer]` and set it to be enabled like so:
```
[UWeb.WebServer]
Applications[0]=xWebAdmin.UTServerAdmin
ApplicationPaths[0]=/ServerAdmin
Applications[1]=xWebAdmin.UTImageServer
ApplicationPaths[1]=/images
bEnabled=True
ListenPort=8075
```
To be able to access the web admin panel, you must provide a base admin password.  Find `[Engine.AccessControl]` and set a password for `AdminPassword=`.  Once finished, save and launch your server so you can test to make sure web admin is working.

## Enabling Map Voting
In web admin you can enable the server to use map lists for voting (so players don't vote for undesired maps).  You can also do this via the `DarkestHour.ini`, but doing it from web admin is easier.  You will find the check box under `Defaults > Map Voting` and look for `Use MapLists`.  To make sure the server properly saves, shut down the server and restart (a crash will likely cause this change to not save).  

## Configuring the map list (active map rotation)
In web admin you can edit the default map rotation by adjusting which maps are on or off the rotation.  Once finished click `Save` and then `Use` at the top.  You can also setup multiple and different lists if needed.

## Enabling Fast Downloading
You'll probably want custom content on your server and therefore you will need a redirect to another host (can be a web host).  Players will be redirected to download from this location instead of the server.  Make sure the FDL location is accessible and put in the URL `RedirectToURL` in `DarkestHour.ini`.

## Configuring the Admin Mutator
DH 6.0 now comes with an admin mutator, which isn't fully supported yet, but can be useful for those that do a lot of in game administration.  There are a few ways to enable a mutator, the best way is as an argument in the launch command line.  Enable the admin mutator as a mutator in the command line.  For each new argument, you add a `?` to separate the arguments.  For example:

```
ucc server DH-Brecourt.rom?game=DH_Engine.DarkestHourGame?MaxPlayers=64?Mutator=DH_AdminMenuMutator.DHAdminMenuMutator -log=ServerLog.log -mod=DarkestHour -ini=DarkestHour.ini
```

Next, you will need to add the following to the end of your `DarkestHour.ini` file:

```
[DH_AdminMenuMutator_WIP.DH_AdminMenuMutator]
bBypassAdminLogin=True
bParaDropPlayerAllowed=True
bShowRealismMenu=True
```

Add the above with the desired settings at the bottom of the `DarkestHour.ini`

## Adjust the map voting time
We recommend reducing the default map voting time from 70 seconds to 20-30 seconds.  You can do this in web admin under `Defaults > Map Voting` and modifying `Voting Time Limit`.