Howdy!
This page is WIP expect some changes

If you're reading this, it's assumed you know partially know how Github Actions works (if not you can view the documentation [**here**](https://docs.github.com/en/actions/reference))

-Synchro

# Continuous Integration
## Workflow and runners
CI is handled in a single workflow: located at [`.github/workflows/naev_ci.yml`](https://github.com/naev/naev/blob/main/.github/workflows/naev_ci.yml) and is triggered when a pull request is submitted, or a push has been made the the Naev repository.

You can view the status of any CI runs in the 'Actions' tab on the main repository page, or by going [**here**](https://github.com/naev/naev/actions?query=workflow%3ACI)

This workflow starts 5 'jobs' per run:
  * Package_Source (Tests packaging of the dist, and is required by all additional jobs)
  * Linux_Compile_Naev (This job is a matrix, and spawns 3 children. Each of these children test-build Naev in our 3 Linux testing environments.)  
  * Windows_Compile_Naev (Cross-compiles Naev for Windows platforms, making use of the [M cross environment.](https://mxe.cc/#introduction)
  * Darwin_Compile_Naev (Cross-compiles Naev for macOS platforms (SDK Level 10.3), making use of the [OSXCross toolchain.](https://github.com/tpoechtrager/osxcross)
  * Lua_Documentation  (Tests the build process of the LUA, C, and GraphViz project documentation.)

These runners will install the needed build dependencies and attempt to compile Naev. 

## Build Environments and Lua Documentation

Linux builds are run in Ubuntu, Windows builds are run in a MINGW64 environment via [MSYS2](https://www.msys2.org/), and on macOS via [Homebrew](https://brew.sh/)

After Naev compiles successfully and the trigger was a push to the Naev repository; the Lua Documentation in `docs/lua` is generated on the Lua Documentation runner. This is done via `make -C docs`. Assuming this is generated successfully; the SSH key required to upload the outputs via rsync is installed, and the outputs are uploaded to https://naev.org/api.

## Build Artefacts and Build Health

Build artefacts and any errors are available after workflow completion in the run overview. An example is found [**here**](https://github.com/naev/naev/actions/runs/238765456)

The build health is visible in the header of [Readme.md](https://github.com/naev/naev/blob/master/Readme.md) or right here: ![CI](https://github.com/naev/naev/workflows/CI/badge.svg)

