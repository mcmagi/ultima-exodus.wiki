Setting Up the Environment
==========================

The following instructions explain how to set up the [[Build Environment]] after checking out the source code from the Mercurial repository.

1. Install Ultima games
    * Create the sub-directory `game` in the project
    * Create three sub-directories of `game`: `u2orig`, `u3orig`, `u5orig`
    * Install/copy the original (non-upgraded) Ultima 2, 3, and 5 into these respective directories.
2.  Makefile configuration
    * Open the file `Makefile.include` in your source code editor
    * Edit the locations to the various programs as necessary (`gcc`, `wcc`, `fasm`, `zip`, unzip`)
3.  Initial build
    * run `make` (implicitly runs `compile`, `package`, and `install` targets)
    * This will compile all binaries, create upgrade package zip files, copies the original game files into `game/u2up`, `game/u3up`, and `game/u5up`, applies the patches, and installs the upgrade.
    * Future invocations of the `install` target will not copy original game files or apply patches.  It will only install the upgrade.

