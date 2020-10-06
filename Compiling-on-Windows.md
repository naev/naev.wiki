
This is a short guide on how to set up a compiling environment on Windows, and using it to compile Naev.

## Setting up your compiling environment
* Go to the [MSYS2 download page](https://www.msys2.org/) and download the installer. Run this installer and install to the default location.
* When the installation is complete; follow the instructions on the MSYS2 site, then start the msys2 shell. You can do this via the start menu, or by running `msys2.exe` in your MSYS2 installation directory.
* When the command prompt comes up for the first time, you need to install the required packages to build Naev. Simply paste the following into your command prompt (via the right mouse button) and hit enter.

To build a **32bit** binary, install the following:
```bash
pacman -S mingw-w64-i686-toolchain mingw-w64-i686-SDL2 mingw-w64-i686-SDL2_mixer 
mingw-w64-i686-SDL2_image mingw-w64-i686-libxml2 mingw-w64-i686-libpng \
mingw-w64-i686-openal mingw-w64-i686-libvorbis mingw-w64-i686-fontconfig \
mingw-w64-i686-freetype mingw-w64-i686-luajit mingw-w64-i686-nsis autoconf \
autoconf-archive automake automake-wrapper git intltool itstool python3-pip zip
```
To build a **64bit** binary, install the following:
```bash
pacman -S mingw-w64-x86_64-toolchain mingw-w64-x86_64-SDL2 mingw-w64-x86_64-SDL2_mixer 
mingw-w64-x86_64-SDL2_image mingw-w64-x86_64-libxml2 mingw-w64-x86_64-libpng \
mingw-w64-x86_64-openal mingw-w64-x86_64-libvorbis mingw-w64-x86_64-fontconfig \
mingw-w64-x86_64-freetype mingw-w64-x86_64-luajit mingw-w64-i686-nsis autoconf \
autoconf-archive automake automake-wrapper git intltool itstool python3-pip zip
```
When asked to proceed with the installation, press y and hit enter.

## Building
There are two environments; one for 32-bit (mingw32) and one for 64-bit (mingw64) compilation. If you do not know which one to use, use the 64-bit version. 

Begin by starting either environment via the start menu, or by running `mingw64.exe` or `mingw32.exe` in your MSYS2 installation directory.

### Step 1:

Clone the git repo. You can do this by entering:

```bash
git clone https://github.com/naev/naev.git <dir>
```
Where \<dir\> is the name of the subdirectory to clone into.

Before trying to build, make sure you are in the folder of your git repo. In case it wasn't obvious, you can use the following command:

```bash
cd <path-to-repo>
```

With the command "pwd" you can check if you are in the right folder.

### Step 2:

First run:

```bash
./autogen.sh
```
**Note:** You should only need to do this once. And if you are using a source tarball and not using git, you do not need to run autogen.sh

### Step 3:

When ready, just run:

```bash
./configure
```

Followed by

```bash
make -j$(nproc --all)
```

If everything went without any errors, the compiled executable should be automatically copied to your Naev directory. If you can't find it, however, it may be in the src subdirectory. You are now ready to play!

**Tip:** If you have a multi-core CPU, you may tell make to use multiple jobs at the same time by specifying the `-j$(nproc --all)` parameter, this will compile Naev with the maximum amount of CPU threads you have available.

**Note:** If you do not have itstool installed, xgettext will be used. This currently does not work on windows so use of itstool is required.
### Building the release installer and zip:

From the root of the cloned repo folder run the following; An NSIS installer and a zip with all the DLLS required to play outside of MSYS2 will be generated.

```bash
./extras/windows/packageWindows.sh
```

**Note:** If you start Naev from anywhere other than the MSYS command prompt, the game may complain about missing DLL files. You can run the above script and a zipped folder with all the needed DLLs will be generated