The Red Orchestra SDK is a buggy piece of garbage that's prone to crashing frequently if you don't know what kinds of things to avoid. This page is for enumerating all the ways the SDK fails us every day.

# Bugs
* The SDK can sometimes initialize with a white space where the viewports are supposed to be. To fix this, go to `View`>`Viewports`>`Configure...` then click`OK`.
* Some maps hang when loading and report no issues. The level can be loaded in SP, but not on a dedicated server. https://github.com/DarklightGames/DarkestHour/issues/1105
* Exporting assets from packages will fail if the target directory has "special characters" (eg. `C:\Users\mikołaj\Desktop\tex`). It's likely that any path that can't be directly converted to [Windows-1252](https://en.wikipedia.org/wiki/Windows-1252) encoding will fail.

# Crashes
* Undoing (`Ctrl`+`Z`) any action that involves a `Projector` actor will generate [this crash](https://gist.github.com/cmbasnett/91f46bf32fa50be400fcc8cf09d963be).