`make` is a Python script that compiles scripts for modifications of Red Orchestra: Ostfront such as `DarkestHourDev`.

Unlike `ucc.exe` and WOTgreal, `make` will copy successfully compiled packages to their respective folders.

Like `ucc.exe`, it will only attempt to compile and perform file operations on packages that are listed in the `<ModName>.ini`'s `EditPackages` entries.

By default, `make.py` will only build for packages that have changed since the last build. If you get yourself into a bind, and you want to compile all packages from scratch, you can supply the `-clean` argument.

# Usage


```
usage: make.py [-h] -mod MOD [-clean] [-dumpint] dir

positional arguments:
  dir         root directory

optional arguments:
  -h, --help  show this help message and exit
  -mod MOD    mod name
  -clean      compile all packages
  -dumpint    dump localization files (.int)
```