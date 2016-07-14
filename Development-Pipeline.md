# Repository
This Git repository contain all code (`*.uc`) and asset files (eg. textures, static meshes etc.). This one-repository, source-only approach has several key benefits:

* Synchronicity of code and assets
* Assets can be locally branched
* Every commit is a self-contained build snapshot

Unlike the previous two-repository approach, build artifacts such as compiled binary files (`*.u`) are not stored in the repository. As a result, users are required to compile binaries before they are able to run `DarkestHourDev`.

We recommend using a Git GUI program such as [SmartGit](http://www.syntevo.com/smartgit/) for managing your repository.

# Compiling

Compiling `DarkestHourDev` is done by running [[make]]