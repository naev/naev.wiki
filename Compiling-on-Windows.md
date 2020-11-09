This is a short guide on how to set up a compiling environment on Windows, and using it to compile Naev.
Refer to [https://github.com/naev/naev/wiki/Compiling-on-Windows/dbc2fc725678fb27ab3735ce5fee64e447521d42](a recent version of this page) for info about older workflows to be retired after Naev 0.8.0 (autotools builds, 32-bit builds).

## Setting up your compiling environment
### Windows 
* Go to the [MSYS2 download page](https://www.msys2.org/) and download the installer. Run this installer and install to the default location.
* When the installation is complete; follow the instructions on the MSYS2 site, then start the msys2 shell. You can do this via the start menu, or by running `msys2.exe` in your MSYS2 installation directory.
* When the command prompt comes up for the first time, you need to install the required packages to build Naev. Simply paste the following into your command prompt (via the right mouse button) and hit enter.

To build, install the following:
```bash
pacman -S mingw-w64-x86_64-toolchain mingw-w64-x86_64-SDL2 mingw-w64-x86_64-SDL2_mixer 
mingw-w64-x86_64-SDL2_image mingw-w64-x86_64-libxml2 mingw-w64-x86_64-libpng \
mingw-w64-x86_64-openal mingw-w64-x86_64-libvorbis mingw-w64-x86_64-fontconfig \
mingw-w64-x86_64-freetype mingw-w64-x86_64-luajit mingw-w64-i686-nsis autoconf \
autoconf-archive automake automake-wrapper git intltool itstool python3-pip zip
```
When asked to proceed with the installation, press y and hit enter.

### Linux
Naev is gaining support for cross-compilation.
The setup will depend on your distribution.
For example, on Arch Linux, it's smart to use a system mingw-w64-suitesparse package, critical **not** to use a system mingw-w64-luajit package (as of 2020-11-09 they're all broken), expedient to use wine-x64 instead of a complete Wine installation, and reasonable to use a helper like [yay](https://github.com/Jguer/yay) to handle installing from the AUR.
Thus, the setup could look like
```bash
pacman -S git meson lib32-gcc-libs nsis python-pip
yay -S mingw-w64-gcc mingw-w64-pkg-config wine-x64 mingw-w64-openblas-lapack mingw-w64-metis              
# Manually build mingw-w64-gmp from AUR, after correcting the dependency on wine.
yay -S mingw-w64-freetype2-bootstrap mingw-w64-gettext mingw-w64-libpng mingw-w64-libxml2 mingw-w64-openal mingw-w64-sdl2_mixer mingw-w64-suitesparse                                                        
```
You will also need a [https://mesonbuild.com/Cross-compilation.html](cross file) for the Meson build.
This setup could look like
```bash
curl -O --output-dir ~/.local/share/meson/cross/ https://raw.githubusercontent.com/mesonbuild/meson/master/cross/linux-mingw-w64-64bit.txt
$EDITOR ~/.local/share/meson/cross/linux-mingw-w64-64bit.txt
```
(and update it to match the installed paths, e.g. "sys_root = '/'".)

**Note:** As of 2020-11-09, support for cross-builds is only complete on the [ProjectSynchro/ci_changes](https://github.com/ProjectSynchro/naev/tree/ci_changes) branch. Although these instructions advise against using a system x86_64-w64-luajit package, the alternative requires merging [https://github.com/ProjectSynchro/naev/pull/14/](a PR) and [https://github.com/naev/naev/commit/a5afed6cee8a755da609f441a47cd58bf36198d9](naev/master) with that branch.

## Building
Begin by starting either environment via the start menu, or by running `mingw64.exe` in your MSYS2 installation directory. (On Linux, simply open a terminal.)

### Step 1:

Clone the git repo. You can do this by entering:

```bash
git clone https://github.com/naev/naev.git <dir>
```
Where \<dir\> is the name of the subdirectory to clone into (defaulting to "naev").

Before trying to build, make sure you are in the folder of your git repo. In case it wasn't obvious, you can use the following command:

```bash
cd <path-to-repo>
```

With the command "pwd" you can check if you are in the right folder.

### Step 2:

If you're building on Windows, you should now run

```bash
meson setup <build dir> .
```

If cross-compiling on Linux, you'll need an extra argument:
```bash
meson setup <build dir> . --cross-file linux-mingw-w64-64bit.txt
```

You can choose any location for the build directory -- most usefully, outside the source tree, for example "../build-naev".
**Note:** You should only need to do this once.

### Step 3:

When ready, just `cd` into the `<build dir>` created on step 2, and run

```bash
meson compile
```

If everything went without any errors, you should have a naev.exe in the current directory! However, it may not be able to find the DLL files it needs to start.

**Note:** If you do not have itstool installed, xgettext will be used. This currently does not work on windows so use of itstool is required.
### Building the release installer and zip:

From the root of the cloned repo folder run the following; An NSIS installer and a zip with all the DLLS required to play outside of MSYS2 will be generated.

```bash
./extras/windows/packageWindows.sh
```

**Note:** If you start Naev from anywhere other than the MSYS command prompt, the game may complain about missing DLL files. You can run the above script and a zipped folder with all the needed DLLs will be generated