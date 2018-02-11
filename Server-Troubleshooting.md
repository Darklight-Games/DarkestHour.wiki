# Artillery does not work after upgrading my server to `v8.0.3`.
v8.0.3 added a new package, `DH_Artillery`. Due to the way packages are handled in the UT2004 engine, you must manually add new code packages to your server's existing configuration file. To fix this, follow these steps:

1. Open your server's `/System/DarkestHour.ini` file.
2. Navigate to the `[Engine.GameEngine]` section.
3. Add the following line to the bottom of that section:
```
ServerPackages=DH_Artillery
```
4. Save the file.