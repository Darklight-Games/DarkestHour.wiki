# Repository
In past, we had maintained two separate repositories: a Git repository for code, and a Subversion repository for assets. This worked for many years, but as the project became more complicated, the flaws in this approach became more apparent. The biggest and most obvious problem with this approach is that the code and asset repositories could become "de-synchronized", which made maintaining branches all but impossible.

On July 13th of 2016, this Git repository was made to contain all code (`*.uc`) and asset files (eg. textures, static meshes etc.). This one-repository, source-only approach has several benefits:

* Source-only repository acts as [single source of truth](https://en.wikipedia.org/wiki/Single_source_of_truth)
* Consistent build snapshots at every commit
* Assets files are able to be locally branched

Unlike the previous two-repository approach, build artifacts such as compiled binary files (`*.u`) are not stored in the repository. As a result, users are required to compile binaries before they are able to run `DarkestHourDev`.

# Compiling

Compiling `DarkestHourDev` is done by running [[make]]