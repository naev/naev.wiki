Howdy!
This page is WIP expect some changes

If you're reading this, it's assumed you know partially know how Github Actions works (if not you can view the documentation [**here**](https://docs.github.com/en/actions/reference))

-- Jack ([ProjectSynchro](https://github.com/ProjectSynchro) on Github)

# Continuous Integration
## Workflow and runners
CI is handled in a single workflow located at [`.github/workflows/naev_ci.yml`](https://github.com/naev/naev/blob/main/.github/workflows/naev_ci.yml) and is triggered when a pull request is submitted, or a push has been made the the [`naev/naev`](https://github.com/naev/naev/) repository.

You can view the status of any CI runs in the 'Actions' tab on the main repository page. \
You can also click here: [![CI](https://github.com/naev/naev/actions/workflows/naev_ci.yml/badge.svg)](https://github.com/naev/naev/actions/workflows/naev_ci.yml)

This workflow starts 5 'jobs' per run:
  * [`Package_Source`](#Package_Source) (Tests packaging of the dist, and is required by all additional jobs)
  * [`Linux_Compile_Naev`](#Linux_Compile_Naev) (This job is a matrix, and spawns 3 children. Each of these children test-build Naev in our 3 Linux testing environments.)  
  * [`Windows_Compile_Naev`](#Windows_Compile_Naev) (Cross-compiles Naev for Windows platforms, making use of the [MinGW toolchain.](https://fedoraproject.org/wiki/MinGW)
  * [`Darwin_Compile_Naev`](#Darwin_Compile_Naev) (Cross-compiles Naev for macOS platforms (SDK Level 10.3), making use of the [OSXCross toolchain.](https://github.com/tpoechtrager/osxcross)
  * [`Lua_Lint`](#Lua_Lint)  (Lints our lua scripts., making use of [luacheck](https://github.com/mpeterv/luacheck).)
  * [`Lua_Documentation`](#Lua_Documentation)  (Tests the build process of the Lua, C, and GraphViz project documentation.)

These jobs will attempt to compile Naev. 

## Build Environments

All build environments are built in the form of [Docker](https://docs.docker.com/get-started/overview/) containers. 
These containers are used for all jobs in our CI and CD workflows, from test builds to documentation generation.

Our current Infrastructure dockerfiles and sources are located [**here**](https://github.com/naev/naev-infrastructure).
Further details about each image will be documented on the wiki [**here**](https://github.com/naev/naev-infrastructure/wiki)

All platforms that are not native Linux, are cross compiled using these configured environments, with assistance of the [Meson cross-files](https://mesonbuild.com/Cross-compilation.html) located [**here**](https://github.com/naev/naev/tree/main/utils/build).
These `ini` files define which tools should be used when test-building Naev, in the case of Windows builds, build tool wrappers for the [MinGW toolchain](https://fedoraproject.org/wiki/MinGW) are referenced in [`windows_cross_mingw.ini`](https://github.com/naev/naev/blob/main/utils/build/windows_cross_mingw.ini).

## Workflow Jobs

### Package_Source

This job is responsible for testing if the Naev dist can be properly generated from the source tree. If this job fails to run, none of the below jobs will start and the CI run will be considered a failure.

There are 3 `steps` for this job
  * "Checkout Naev Repository"
    * Checks out the [`naev/naev`](https://github.com/naev/naev/) repository to the work folder under the sub-directory of 'source'. This also includes any git submodules as well.
  * "Package Dist"
    * Runs `meson setup` and `meson dist`, outputting a tar.xz archive and SHA256 Checksum.
  * "Upload Dist Artifact"
    * Uploads the outputs of the prior step (e.g. naev-*.*.*.tar.xz) for use with the later jobs, as they make use of the Naev dist for builds.
    * This artefact is named `naev-dist-GITSHA`

### Linux_Compile_Naev 

This job is responsible for test building Naev in our 3 Linux build environments, and is directly dependant on the [Package_Source](#package_source) job. 

These environments are: 
  * [naev-linux-latest](https://github.com/users/ProjectSynchro/packages/container/package/naev-linux-latest)
    * This image is based on [Fedora Rawhide](https://fedoraproject.org/wiki/Releases/Rawhide), and features very close to upstream versions of dependencies such as [SDL](https://www.libsdl.org/index.php), and utilities such as [Meson](https://mesonbuild.com/).
  * [naev-linux-lts](https://github.com/users/ProjectSynchro/packages/container/package/naev-linux-lts)
    * This image is based on [CentOS 7](https://wiki.centos.org/action/show/Manuals/ReleaseNotes/CentOS7.2009?action=show&redirect=Manuals%2FReleaseNotes%2FCentOS7), and is used for building Linux releases outside of Steam. It has back-ported versions of utilities such as [Meson](https://mesonbuild.com/) preinstalled and provides a long lasting release target.
  * [naev-steamruntime](https://github.com/users/ProjectSynchro/packages/container/package/naev-steamruntime)
    * This image is based on [Steam Runtime 2: Soldier](https://gitlab.steamos.cloud/steamrt/steamrt/-/blob/steamrt/soldier/README.md), and is used for building Linux releases for Steam. It has back-ported versions of utilities such as [Meson](https://mesonbuild.com/) preinstalled and provides a supported and stable Steam Linux release target.

#### Test-build steps

These steps are more-or-less copy paste for all platforms we test for, however each platform has it's share of special options that need to be passed into Meson to succeed in building.

  * Get Source
    * Downloads the `naev-dist-GITSHA` artefact from the [Package_Source](#package_source) job for use in later steps.
  * Extract Source
    * Extracts `naev-*.*.*.tar.xz` to the working directory, under the sub-directory of 'source'.
  * Meson Setup
    * Runs `meson setup` configuring a meson build into the sub-directory of 'build'.
  * Upload Setup Log
    * Regardless of the success of the 'Meson Setup' step, a setup log will be uploaded to help debug potential build issues.
    * This artefact is named `imagename-GITSHA-setup-log`
  * Meson Compile
    * Runs `meson compile` in the 'build' sub-directory, test-building Naev.
  * Upload Compile Log
    * Regardless of the success of the 'Meson Compile' step, a compile log will be uploaded to help debug potential compilation errors or warnings.
    * This artefact is named `imagename-GITSHA-compile-log`
  * Upload Build Artifacts
    * The contents of the 'build' directory are compressed and uploaded for developers to download and further test on their own machines.
    * This artefact is named `imagename-GITSHA-buildArtifacts`
  * Test Install
    * This step will run `meson install` testing the installation steps defined in the project [meson.build](https://github.com/naev/naev/blob/main/meson.build).
  * Upload Install Log
    * Regardless of the success of the 'Test Install' step, an install log will be uploaded to help debug potential installation errors.
    * This artefact is named `imagename-GITSHA-install-log`

#### Linux-specific steps

These steps are only run for the [Linux_Compile_Naev ](#linux_compile_naev) job.

  * Compile AppImage
    * This job calls on [`utils/buildAppImage.sh`](https://github.com/naev/naev/blob/main/utils/buildAppImage.sh) to test-build a release [AppImage](https://docs.appimage.org/introduction/index.html). Passing this check is a prerequisite for a [release](https://github.com/naev/naev/wiki/Releasing) to be considered `taggable`, as this script is also used with our [Continuous Deployment](#continuous-deployment) setup for Linux releases on [Itch.io](https://naev.itch.io/naev) and [Github](https://github.com/naev/naev/releases).
  * Upload AppImage Compile Log
    * Regardless of the success of the 'Compile AppImage' step, an AppImage compile log will be uploaded to help debug potential compilation errors or warnings.
    * This artefact is named `imagename-GITSHA-AppImageBuild-log`

### Windows_Compile_Naev

This job is responsible for test building Naev in our Windows build environment, and is directly dependant on the [Package_Source](#package_source) job. 

This environment is: 
  * [naev-windows](https://github.com/users/ProjectSynchro/packages/container/package/naev-windows)
    * This image is based on [`fedora-minimal:latest`](https://registry.fedoraproject.org/repo/fedora-minimal/tags/), and makes use of the [MinGW toolchain](https://fedoraproject.org/wiki/MinGW). Additionally, build tools like [Meson](https://mesonbuild.com/) are available and configured to be on PATH.

Build steps are outlined here: [**Test-build steps**](#test-build-steps)

#### Windows-specific notes

Windows builds make use of the cross-file in [`utils/build/windows_cross_mingw.ini`](https://github.com/naev/naev/blob/main/utils/build/windows_cross_mingw.ini) as this defines which tool wrappers should be used.

### Darwin_Compile_Naev

This job is responsible for test building Naev in our Darwin/macOS build environment, and is directly dependant on the [Package_Source](#package_source) job.  

This environment is: 
  * [naev-macos](https://github.com/users/ProjectSynchro/packages/container/package/naev-macos)
    * This image is based on [`fedora-minimal:latest`](https://registry.fedoraproject.org/repo/fedora-minimal/tags/), and makes use of the [OSXCross toolchain.](https://github.com/tpoechtrager/osxcross) Additionally, build tools like [Meson](https://mesonbuild.com/) are available and configured to be on PATH.

Build steps are outlined here: [**Test-build steps**](#test-build-steps)

#### macOS-specific notes

macOS builds make use of the cross-file in [`utils/build/macos_cross_osxcross.ini`](https://github.com/naev/naev/blob/main/utils/build/macos_cross_osxcross.ini) as this defines which tool wrappers should be used.

### Lua_Lint

This job is responsible for running [luacheck](https://github.com/mpeterv/luacheck) using our [`naev-linux-latest`](https://github.com/users/ProjectSynchro/packages/container/package/naev-linux-latest) build environment, and is directly dependant on all previously mentioned jobs.

The definition file that houses all rules that [luacheck](https://github.com/mpeterv/luacheck) follows is located in [`.luacheckrc`](https://github.com/naev/naev/blob/main/.luacheckrc)

#### Job steps

  * Get Source
    * Downloads the `naev-dist-GITSHA` artefact from the [Package_Source](#package_source) job for use in later steps.
  * Extract Source
    * Extracts `naev-*.*.*.tar.xz` to the working directory, under the sub-directory of 'source'.
  * Meson Setup
    * Runs `meson setup` configuring a meson build into the sub-directory of 'build'.
  * Meson Test
    * Runs `meson compile` in the 'build' sub-directory, test-building Naev.
  * Upload Test Log
    * Regardless of the success of the 'Meson Test' step, a test log will be uploaded to help clean up any code issues. 
    * This artefact is named `GITSHA-lualint-testlog`

### Lua_Documentation

This job is responsible for test building Naev documentaiton using our [`naev-docs`](https://github.com/users/ProjectSynchro/packages/container/package/naev-docs) environment, and is directly dependant on [Lua_Lint](#lua_lint).

#### Job steps

  * Get Source
    * Downloads the `naev-dist-GITSHA` artefact from the [Package_Source](#package_source) job for use in later steps.
  * Extract Source
    * Extracts `naev-*.*.*.tar.xz` to the working directory, under the sub-directory of 'source'.
  * Meson Setup
    * Runs `meson setup` configuring a meson build into the sub-directory of 'build', and disabling the naev executable from being built.
  * Meson Compile
    * Runs `meson compile` in the 'build' sub-directory, test-building Naev Documentation.
  * Upload Compile Log
    * If the 'Meson Compile' step fails, a build log will be uploaded to help diagnose issues. 
    * This artefact is named `GITSHA-ldoc-log`
  * Trigger API Documentation Update
    * This step is triggered by a `push` trigger and will not run on a fork. It sends a `repository_dispatch` trigger to the [`naev/naev.github.io`](https://github.com/naev/naev.github.io/) repository to start the deployment of the API documentation, ensuring it remains synced with development.

View the deployment status here: [![Build and Publish Website](https://github.com/naev/naev.github.io/actions/workflows/website_publish.yml/badge.svg)](https://github.com/naev/naev.github.io/actions/workflows/website_publish.yml) \
If it is successful; the updated documentation is visible here: [**Naev Lua API**](https://naev.org/api).

## Build Artefacts and Build Health

Build artefacts and any errors are available after workflow completion in the run overview (for up to 30 days). An example can be found [**here**](https://github.com/naev/naev/actions/runs/1537045444)

CI build health is visible in the header of [Readme.md](https://github.com/naev/naev/blob/master/Readme.md) or right here: \
![CI](https://github.com/naev/naev/workflows/CI/badge.svg)

# Continuous Deployment
**This section is WIP**
-- Jack ([ProjectSynchro](https://github.com/ProjectSynchro) on Github)