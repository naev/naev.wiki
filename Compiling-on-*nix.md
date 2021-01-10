This is a short guide to compiling Naev on *nix-based systems.

# Dependencies
First install the Naev dependencies. They should be fairly common on most systems. They are:

* SDL
* OpenGL
* libxml 2
* Freetype 2
* libpng 1.2
* OpenAL
* libvorbis
* binutils
* libzip

## Debian Wheezy, Ubuntu 14.04 and Newer
Since 0.6.0-beta2, Naev's official binaries use SDL 2, available since Ubuntu 14.04 and Debian Wheezy (via wheezy-backports).

Dependencies for SDL 2 versions of Naev can be installed with:

```sh
apt-get install libsdl2-2.0-0 libsdl2-image-2.0-0 libgl1-mesa-dri \
  libxml2 libfreetype6 libpng-dev libopenal1 libvorbis0a libzip2
```

For compiling, you'll need the additional:

```sh
apt-get install build-essential automake libsdl2-dev libsdl2-image-dev \
  libgl1-mesa-dev libxml2-dev libfreetype6-dev libpng12-dev libopenal-dev \
  libvorbis-dev binutils-dev libzip-dev libiberty-dev autopoint intltool \
  autoconf-archive libfontconfig1-dev itstool
```

## Gentoo

```sh
emerge media-libs/libsdl media-libs/sdl-image virtual/opengl\
  dev-libs/libxml2 media-libs/freetype media-libs/libpng media-libs/openal\
  media-libs/libvorbis sys-devel/binutils dev-libs/libzip
```

## Arch
First make sure you have autotools and pkg-config installed:

```sh
pacman -S --needed automake autoconf autoconf-archive pkg-config
```

Then, install the dependencies:

```sh
pacman -S --needed sdl2 sdl2_image libxml2 freetype2 libpng libvorbis libzip
```

## Fedora and Other RHEL-based Distributions
To compile Naev you'll need to install the following packages:

```sh
sudo dnf install make automake gcc intltool autoconf-archive SDL2-devel SDL2_image-devel \
  libxml2-devel fontconfig-devel libpng12-devel openal-soft-devel libvorbis-devel \
  binutils-devel libzip-devel gettext-devel mesa-libGLU-devel itstool
```

For running a prebuilt or compiled binary, make sure you have the following packages installed:

```sh
sudo dnf install SDL2 SDL2_image mesa-libGLU libxml2 \
  fontconfig libpng12 openal-soft libvorbis libzip 
```

## Compiling
First, clone the Git repository. Make sure to pull to submodules with:

```sh
git submodule init
git submodule update
```

If using Git, create the build directory with:

```sh
meson build
```

Move into the build directory with:

```sh
cd build
```

And proceed to compile with:

```sh
meson compile
```

If all went well you should see something like:

```
$ meson compile
Found runner: ['/usr/bin/ninja']
ninja: Entering directory `.'
[21/196] Generating gen-desktop-entry with a custom command
Creating new desktop-entry file 'org.naev.naev.desktop' using data from 'org.naev.naev.metainfo.xml'
[40/196] Generating ldoc with a custom command
reading configuration from ../docs/lua/config.ld
output written to /tmp/naev/build/docs/lua
[196/196] Linking target naev
```

Indicating the binary was built. Now you can run naev with:

```sh
./naev.sh
```

Enjoy!