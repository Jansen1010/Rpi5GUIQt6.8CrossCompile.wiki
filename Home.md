# Raspberry Pi 5 with Raspios Bookworm GUI Qt 6.8.3 Cross Compile

### Hardware:
Host [PC/Laptop]: Ubuntu 22.04 x86_64 AMD/Intel machine (or virtual machine)<br>
Target Raspberry Pi 5<br>


### Software:
Raspberry Pi Bookworm full 64 bit (2025-05-13)<br>
Toolchain: gcc 12.2.0, Binutils 2.40, Glibc 2.36 (built by ourself)<br>
Cmake: Cmake 3.30.5 download from Qt<br>
Qt Creator: QtCreator 17.0.1 download from Qt<br>

### Others:
Qt framework for Raspberry Pi 5 will be install at host PC here:<br>
~/embedded/RPi5Qt6.8-64GUI/<br>
Assumed Raspberry Pi's IP is 192.168.1.121<br>

## Setup Raspberry Pi 5
Download raspiOS from https://www.raspberrypi.com/software/operating-systems
2025-05-13-raspios-bookworm-arm64.img.xz: 64bit Raspberry Pi OS with desktop (not with recommended Software)<br>
Flash image to SD-card with Balena Etcher<br>
Follow the installation and don't forget the setting for remote connect (ssh)<br>
Connect to the RPi with ssh, in my case to IP address 192.168.1.121 and user pi, from your Ubuntu host<br>
```
ssh pi@192.168.1.121
```
### Important! DO NOT UPGRADE YOUR RASPIOS
An upgrade to RaspiOS still causes Qt cross-compiled programs to fail to run.<br>

### Install neccessory libraries:
```
sudo apt-get install libboost-all-dev libudev-dev libinput-dev libts-dev libmtdev-dev libjpeg-dev \
   libfontconfig1-dev libssl-dev libdbus-1-dev libglib2.0-dev libxkbcommon-dev libegl1-mesa-dev \
   libgbm-dev libgles2-mesa-dev mesa-common-dev libasound2-dev libpulse-dev gstreamer1.0-omx \
   libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev  gstreamer1.0-alsa libvpx-dev libsrtp2-dev \
   libsnappy-dev libnss3-dev "^libxcb.*" flex bison libxslt-dev ruby gperf libbz2-dev libcups2-dev \
   libatkmm-1.6-dev libxi6 libxcomposite1 libfreetype6-dev libicu-dev libsqlite3-dev libxslt1-dev 
```
```
sudo apt install libavcodec-dev libavformat-dev libswscale-dev libx11-dev freetds-dev libsqlite3-dev \
  libpq-dev libiodbc2-dev firebird-dev libxext-dev libxcb1 libxcb1-dev libx11-xcb1 libx11-xcb-dev \
  libxcb-keysyms1 libxcb-keysyms1-dev libxcb-image0 libxcb-image0-dev libxcb-shm0 libxcb-shm0-dev \
  libxcb-icccm4 libxcb-icccm4-dev libxcb-sync1 libxcb-sync-dev libxcb-render-util0 \
  libxcb-render-util0-dev libxcb-xfixes0-dev libxrender-dev libxcb-shape0-dev libxcb-randr0-dev \
  libxcb-glx0-dev libxi-dev libdrm-dev libxcb-xinerama0 libxcb-xinerama0-dev libatspi2.0-dev \
  libxcursor-dev libxcomposite-dev libxdamage-dev libxss-dev libxtst-dev libpci-dev libcap-dev \
  libxrandr-dev libdirectfb-dev libaudio-dev libxkbcommon-x11-dev gdbserver
```
Discover versions of gcc, ld and ldd. Source code of the same version should be downloaded to build cross compiler later.<br>
```
gcc --version
```
Output could be like this:<br>
> gcc (Debian 12.2.0-14) 12.2.0<br>
> Copyright (C) 2022 Free Software Foundation, Inc.<br>
> This is free software; see the source for copying conditions.  There is NO<br>
> warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.<br>
```
ld --version
```
Output could be like this:<br>
> GNU ld (GNU Binutils for Debian) 2.40<br>
> Copyright (C) 2023 Free Software Foundation, Inc.<br>
> This program is free software; you may redistribute it under the terms of<br>
> the GNU General Public License version 3 or (at your option) a later version.<br>
> This program has absolutely no warranty.<br>
```
ldd --version
```
Output could be like this:<br>
> ldd (Debian GLIBC 2.36-9+rpt2+deb12u8) 2.36<br>
> Copyright (C) 2022 Free Software Foundation, Inc.<br>
> This is free software; see the source for copying conditions.  There is NO<br>
> warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.<br>
> Written by Roland McGrath and Ulrich Drepper.<br>
Setup LD_LIBRARY_PATH for Raspberry Pi:<br>
```
nano ~/.bashrc
```
Append following piece of code to the end of the file:<br>
```
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/qt6/lib/
```
## Setup Ubuntu 22.04 LTS
Update to the latest versions of the software packages:<br>
```
sudo apt update
sudo apt upgrade
```
### Install neccessory libraries:
```
sudo apt-get install make build-essential libclang-dev ninja-build gcc git bison python3 gperf pkg-config \
  libfontconfig1-dev libfreetype6-dev libx11-dev libx11-xcb-dev libxext-dev libxfixes-dev libxi-dev \
  libxrender-dev libxcb1-dev libxcb-glx0-dev libxcb-keysyms1-dev libxcb-image0-dev libxcb-shm0-dev \
  libxcb-icccm4-dev libxcb-sync-dev libxcb-xfixes0-dev libxcb-shape0-dev libxcb-randr0-dev \
  libxcb-render-util0-dev libxcb-util-dev libxcb-xinerama0-dev libxcb-xkb-dev libxkbcommon-dev \
  libxkbcommon-x11-dev libatspi2.0-dev libgl1-mesa-dev libglu1-mesa-dev freeglut3-dev build-essential \
  gawk git texinfo bison file wget libssl-dev gdbserver gdb-multiarch libxcb-cursor-dev
```
### Install QtCreator and Cmake:
Download Qt Linux 64 bit online installer from here:<br>
https://www.qt.io/download-open-source
Change it to executable and run:
```
chmod +x qt-online-installer-linux-x64-4.10.0.run
./qt-online-installer-linux-x64-4.10.0.run
```
Select Custom Installation<br>
<img width="1100" height="715" alt="Qt Install Custom Installation" src="https://github.com/user-attachments/assets/e3022149-bb2e-421e-80b7-8ea1e68558f8" />

Select Built Tools then CMake and Qt Creator<br>
<img width="1100" height="715" alt="Qt Install select Cmake and qtcreator" src="https://github.com/user-attachments/assets/c095cec7-e6c7-4720-9dbc-58aa9b177a37" />


Edit your .bashrc<br>
```
nano ~/.bashrc
```
Append following at the end of file:
```
export PATH=$PATH:~/Qt/Tools/CMake/bin
```
Check cmake:
```
cmake --version
```
Output could be like this:<br>
> cmake version 3.30.5<br>
> <br>
> CMake suite maintained and supported by Kitware (kitware.com/cmake).<br>

### Build gcc as a cross compiler
Download necessary source code. You should modify the following commands to your needs. For the time I make this page, they are:<br>
> gcc 12.2.0<br>
> binutils 2.40(ld)<br>
> glibc 2.36(ldd)<br>
```
cd ~
mkdir gcc_all && cd gcc_all
wget https://ftpmirror.gnu.org/binutils/binutils-2.40.tar.bz2
wget https://ftpmirror.gnu.org/glibc/glibc-2.36.tar.bz2
wget https://ftpmirror.gnu.org/gcc/gcc-12.2.0/gcc-12.2.0.tar.gz
git clone --depth=1 https://github.com/raspberrypi/linux
tar xf binutils-2.40.tar.bz2
tar xf glibc-2.36.tar.bz2
tar xf gcc-12.2.0.tar.gz
rm *.tar.*
cd gcc-12.2.0
contrib/download_prerequisites
```
Make a folder for the compiler installation.<br>
```
mkdir $HOME/embedded $HOME/embedded/tools $HOME/embedded/tools/cross-pi5-gcc
```
Export path for cross compile
```
export PATH=$HOME/embedded/tools/cross-pi5-gcc/bin:$PATH
```
Copy the kernel headers in the above folder.<br>
```
cd ~/gcc_all
cd linux
KERNEL=kernel7
make ARCH=arm64 INSTALL_HDR_PATH=/home/jansen/embedded/tools/cross-pi5-gcc/aarch64-linux-gnu headers_install
```
Build Binutils.<br>
```
cd ~/gcc_all
mkdir build-binutils && cd build-binutils
../binutils-2.40/configure --prefix=/home/jansen/embedded/tools/cross-pi5-gcc --target=aarch64-linux-gnu --with-arch=armv8 --disable-multilib
make -j$(nproc)
make install
```
Edit gcc-12.2.0/libsanitizer/asan/asan_linux.cpp.
```
nano ~/gcc_all/gcc-12.2.0/libsanitizer/asan/asan_linux.cpp
```
Add following piece of code at top.
```
#ifndef PATH_MAX
#define PATH_MAX 4096
#endif
```
Do a partial build of gcc.
```
cd ~/gcc_all
mkdir build-gcc && cd build-gcc
../gcc-12.2.0/configure --prefix=/home/jansen/embedded/tools/cross-pi5-gcc --target=aarch64-linux-gnu --enable-languages=c,c++ --disable-multilib
make -j$(nproc) all-gcc
make install-gcc
```
Partially build Glibc.
```
cd ~/gcc_all
mkdir build-glibc && cd build-glibc
../glibc-2.36/configure --prefix=/home/jansen/embedded/tools/cross-pi5-gcc/aarch64-linux-gnu --build=$MACHTYPE --host=aarch64-linux-gnu \
   --target=aarch64-linux-gnu --with-headers=/home/jansen/embedded/tools/cross-pi5-gcc/aarch64-linux-gnu/include --disable-multilib \
   libc_cv_forced_unwind=yes
make install-bootstrap-headers=yes install-headers
make -j$(nproc) csu/subdir_lib
install csu/crt1.o csu/crti.o csu/crtn.o /home/jansen/embedded/tools/cross-pi5-gcc/aarch64-linux-gnu/lib
aarch64-linux-gnu-gcc -nostdlib -nostartfiles -shared -x c /dev/null -o /home/jansen/embedded/tools/cross-pi5-gcc/aarch64-linux-gnu/lib/libc.so
touch /home/jansen/embedded/tools/cross-pi5-gcc/aarch64-linux-gnu/include/gnu/stubs.h
```
Back to gcc.
```
cd ~/gcc_all/build-gcc
make -j$(nproc) all-target-libgcc
make install-target-libgcc
```
Finish building glibc.
```
cd ~/gcc_all/build-glibc
make -j$(nproc)
make install
```
Finish building gcc.
```
cd ~/gcc_all/build-gcc
make -j$(nproc)
make install
```
At this point, we have a full cross compiler toolchain with gcc. Folder gcc_all is not need any more. You can delete it.
```
rm ~/gcc_all -Rf
```
## Building Qt6
Build the whole Qt6 could be too heavy, we only build qtbase at this monent, submodules will build separately later.<br>
Make folders for sysroot and qt6. I create this folders in my host pc directory:<br>
> ~/embedded/RPi5Qt6.8-64GUI
```
mkdir ~/embedded/RPi5Qt6.8-64GUI
cd ~/embedded/RPi5Qt6.8-64GUI
mkdir sysroot sysroot/usr sysroot/opt
mkdir qt6 qt6/host qt6/pi qt6/host-build qt6/pi-build qt6/src
```
Download QtBase source code<br>
```
cd ~/embedded/RPi5Qt6.8-64GUI/qt6/src
wget https://download.qt.io/official_releases/qt/6.8/6.8.3/submodules/qtbase-everywhere-src-6.8.3.tar.xz
tar xf qtbase-everywhere-src-6.8.3.tar.xz
```
### Build Qt6 for host
```
cd ~/embedded/RPi5Qt6.8-64GUI/qt6/host-build/
cmake ../src/qtbase-everywhere-src-6.8.3/ -GNinja -DCMAKE_BUILD_TYPE=Release -DQT_BUILD_EXAMPLES=OFF \
  -DQT_BUILD_TESTS=OFF -DCMAKE_INSTALL_PREFIX=$HOME/embedded/RPi5Qt6.8-64GUI/qt6/host
cmake --build . --parallel $(nproc)
cmake --install .
```
Binaries will be in ~/embedded/RPi5Qt6.8-64GUI/qt6/host<br>
### Build Qt6 for rpi

Copy a few folders from Raspberry Pi using rsync through SSH.
```
cd ~
rsync -avz --rsync-path="sudo rsync" pi@192.168.1.121:/usr/include embedded/RPi5Qt6.8-64GUI/sysroot/usr
rsync -avz --rsync-path="sudo rsync" pi@192.168.1.121:/lib embedded/RPi5Qt6.8-64GUI/sysroot
rsync -avz --rsync-path="sudo rsync" pi@192.168.1.121:/usr/lib embedded/RPi5Qt6.8-64GUI/sysroot/usr 
```
Fix absolute symbolic links<br>
```
cd ~/embedded/RPi5Qt6.8-64GUI
wget https://raw.githubusercontent.com/riscv/riscv-poky/master/scripts/sysroot-relativelinks.py
chmod +x sysroot-relativelinks.py 
python3 sysroot-relativelinks.py sysroot
```

Create a file named toolchain.cmake in ~/embedded/RPi5Qt6.8-64GUI/qt6.<br>
```
nano ~/embedded/RPi5Qt6.8-64GUI/qt6/toolchain.cmake
```
Copy the following to nano:<br>
You need to adjust the line "set(WORKING_DIR /home/user/embedded/RPi5Qt6.8-64GUI)" and "set(TOOLCHAIN_DIR /home/user/embedded/tools/cross-pi5-gcc)" to your environment.
```
cmake_minimum_required(VERSION 3.18)
include_guard(GLOBAL)

set(CMAKE_SYSTEM_NAME Linux)
set(CMAKE_SYSTEM_PROCESSOR arm)

# You should change location of sysroot to your needs.
set(WORKING_DIR /home/user/embedded/RPi5Qt6.8-64GUI)
set(TARGET_SYSROOT ${WORKING_DIR}/sysroot)
set(TARGET_ARCHITECTURE aarch64-linux-gnu)
set(CMAKE_SYSROOT ${TARGET_SYSROOT})

set(ENV{PKG_CONFIG_PATH} $PKG_CONFIG_PATH:${CMAKE_SYSROOT}/usr/lib/${TARGET_ARCHITECTURE}/pkgconfig)
set(ENV{PKG_CONFIG_LIBDIR} /usr/lib/pkgconfig:/usr/share/pkgconfig/:${TARGET_SYSROOT}/usr/lib/${TARGET_ARCHITECTURE}/pkgconfig:${TARGET_SYSROOT}/usr/lib/pkgconfig)
set(ENV{PKG_CONFIG_SYSROOT_DIR} ${CMAKE_SYSROOT})

# You should change location of sysroot to your needs.
set(TOOLCHAIN_DIR /home/user/embedded/tools/cross-pi5-gcc)
set(CMAKE_C_COMPILER ${TOOLCHAIN_DIR}/bin/${TARGET_ARCHITECTURE}-gcc)
set(CMAKE_CXX_COMPILER ${TOOLCHAIN_DIR}/bin/${TARGET_ARCHITECTURE}-g++)

set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -isystem=/usr/include -isystem=/usr/local/include -isystem=/usr/include/${TARGET_ARCHITECTURE}")
set(CMAKE_CXX_FLAGS "${CMAKE_C_FLAGS}")

set(QT_COMPILER_FLAGS "-march=armv8-a")
set(QT_COMPILER_FLAGS_RELEASE "-O2 -pipe")
set(QT_LINKER_FLAGS "-Wl,-O1 -Wl,--hash-style=gnu -Wl,--as-needed -Wl,-rpath-link=${TARGET_SYSROOT}/usr/lib/${TARGET_ARCHITECTURE} -Wl,-rpath-link=${WORKING_DIR}/qt6/pi/lib")

set(CMAKE_FIND_ROOT_PATH_MODE_PROGRAM NEVER)
set(CMAKE_FIND_ROOT_PATH_MODE_LIBRARY ONLY)
set(CMAKE_FIND_ROOT_PATH_MODE_INCLUDE ONLY)
set(CMAKE_FIND_ROOT_PATH_MODE_PACKAGE ONLY)
set(CMAKE_INSTALL_RPATH_USE_LINK_PATH TRUE)
set(CMAKE_BUILD_RPATH ${TARGET_SYSROOT})

include(CMakeInitializeConfigs)

function(cmake_initialize_per_config_variable _PREFIX _DOCSTRING)
  if (_PREFIX MATCHES "CMAKE_(C|CXX|ASM)_FLAGS")
    set(CMAKE_${CMAKE_MATCH_1}_FLAGS_INIT "${QT_COMPILER_FLAGS}")
        
    foreach (config DEBUG RELEASE MINSIZEREL RELWITHDEBINFO)
      if (DEFINED QT_COMPILER_FLAGS_${config})
        set(CMAKE_${CMAKE_MATCH_1}_FLAGS_${config}_INIT "${QT_COMPILER_FLAGS_${config}}")
      endif()
    endforeach()
  endif()


  if (_PREFIX MATCHES "CMAKE_(SHARED|MODULE|EXE)_LINKER_FLAGS")
    foreach (config SHARED MODULE EXE)
      set(CMAKE_${config}_LINKER_FLAGS_INIT "${QT_LINKER_FLAGS}")
    endforeach()
  endif()

  _cmake_initialize_per_config_variable(${ARGV})
endfunction()

set(XCB_PATH_VARIABLE ${TARGET_SYSROOT})

set(GL_INC_DIR ${TARGET_SYSROOT}/usr/include)
set(GL_LIB_DIR ${TARGET_SYSROOT}:${TARGET_SYSROOT}/usr/lib/${TARGET_ARCHITECTURE}/:${TARGET_SYSROOT}/usr:${TARGET_SYSROOT}/usr/lib)

set(EGL_INCLUDE_DIR ${GL_INC_DIR})
set(EGL_LIBRARY ${XCB_PATH_VARIABLE}/usr/lib/${TARGET_ARCHITECTURE}/libEGL.so)

set(OPENGL_INCLUDE_DIR ${GL_INC_DIR})
set(OPENGL_opengl_LIBRARY ${XCB_PATH_VARIABLE}/usr/lib/${TARGET_ARCHITECTURE}/libOpenGL.so)

set(GLESv2_INCLUDE_DIR ${GL_INC_DIR})
set(GLIB_LIBRARY ${XCB_PATH_VARIABLE}/usr/lib/${TARGET_ARCHITECTURE}/libGLESv2.so)

set(GLESv2_INCLUDE_DIR ${GL_INC_DIR})
set(GLESv2_LIBRARY ${XCB_PATH_VARIABLE}/usr/lib/${TARGET_ARCHITECTURE}/libGLESv2.so)

set(gbm_INCLUDE_DIR ${GL_INC_DIR})
set(gbm_LIBRARY ${XCB_PATH_VARIABLE}/usr/lib/${TARGET_ARCHITECTURE}/libgbm.so)

set(Libdrm_INCLUDE_DIR ${GL_INC_DIR})
set(Libdrm_LIBRARY ${XCB_PATH_VARIABLE}/usr/lib/${TARGET_ARCHITECTURE}/libdrm.so)

set(XCB_XCB_INCLUDE_DIR ${GL_INC_DIR})
set(XCB_XCB_LIBRARY ${XCB_PATH_VARIABLE}/usr/lib/${TARGET_ARCHITECTURE}/libxcb.so)

list(APPEND CMAKE_LIBRARY_PATH ${CMAKE_SYSROOT}/usr/lib/${TARGET_ARCHITECTURE})
list(APPEND CMAKE_PREFIX_PATH "/usr/lib/${TARGET_ARCHITECTURE}/cmake")
```
Compile source code for rpi.<br>
```
cd $HOME/embedded/RPi5Qt6.8-64GUI/qt6/pi-build
cmake ../src/qtbase-everywhere-src-6.8.3/ -GNinja -DCMAKE_BUILD_TYPE=Release -DINPUT_opengl=es2 -DQT_BUILD_EXAMPLES=OFF -DQT_BUILD_TESTS=OFF \
   -DQT_HOST_PATH=$HOME/embedded/RPi5Qt6.8-64GUI/qt6/host -DCMAKE_STAGING_PREFIX=$HOME/embedded/RPi5Qt6.8-64GUI/qt6/pi \
   -DCMAKE_INSTALL_PREFIX=/usr/local/qt6 -DCMAKE_TOOLCHAIN_FILE=$HOME/embedded/RPi5Qt6.8-64GUI/qt6/toolchain.cmake \
   -DQT_QMAKE_TARGET_MKSPEC=devices/linux-rasp-pi4-aarch64 -DQT_FEATURE_xcb=ON -DFEATURE_xcb_xlib=ON -DQT_FEATURE_xlib=ON
cmake --build . --parallel $(nproc)
cmake --install .
```
Send the binaries to rpi.<br>
```
rsync -avz --rsync-path="sudo rsync" $HOME/embedded/RPi5Qt6.8-64GUI/qt6/pi/* pi@192.168.1.121:/usr/local/qt6
```
## Setup Qt Creator
Edit -> Preferences...<br>
<img width="964" height="610" alt="Qt Preferences" src="https://github.com/user-attachments/assets/e29f8a36-499e-456a-9097-2594fce61919" />

Set up Devices.<br>
<img width="666" height="408" alt="Qt add device" src="https://github.com/user-attachments/assets/3bb978c9-6eda-430e-a1d1-a7c9678e5234" />

Set up Debuggers.<br>
<img width="964" height="610" alt="Qt add debugger" src="https://github.com/user-attachments/assets/e7693a6e-265b-4782-bbba-3326c5aacbb9" />

Set up Compilers.<br>
<img width="1154" height="674" alt="Qt add compiler" src="https://github.com/user-attachments/assets/92f618e5-3887-454d-9968-2adc1a502481" />

Set up Qt Versions.<br>
<img width="1154" height="674" alt="Qt add Qt version" src="https://github.com/user-attachments/assets/c43a4dfc-2d9a-4e98-a8a2-a863295a3fbe" />

Set up Kits.<br>
<img width="1154" height="762" alt="Qt add Kit" src="https://github.com/user-attachments/assets/5c42f2b2-5500-4dcc-ac84-c59cc8b9581e" />

On CMake Configuration opton, click Change and add follow commands. You should modify the following commands "/home/user" to your environment.
```
-DCMAKE_TOOLCHAIN_FILE:UNINITIALIZED=/home/user/embedded/RPi5Qt6.8-64GUI/qt6/pi/lib/cmake/Qt6/qt.toolchain.cmake
```
<img width="842" height="396" alt="Qt add Kit cmake config" src="https://github.com/user-attachments/assets/07ef92d3-b878-4146-9c37-550e6785bc50" />

### Build a test
Create a Qt Widgets Application for test<br>

Goto Projects Under Run section, add the following setting to Environment section
```
LD_LIBRARY_PATH=:/usr/local/qt6/lib/
DISPLAY=:0
```
Now you can try to run.<br>
At that monent, I still cannot online debug cross compile application.

## Add QML module
Download source code.
```
cd $HOME/embedded/RPi5Qt6.8-64GUI/qt6/src
wget https://download.qt.io/official_releases/qt/6.8/6.8.3/submodules/qtshadertools-everywhere-src-6.8.3.tar.xz
tar xf qtshadertools-everywhere-src-6.8.3.tar.xz
wget https://download.qt.io/official_releases/qt/6.8/6.8.3/submodules/qtdeclarative-everywhere-src-6.8.3.tar.xz
tar xf qtdeclarative-everywhere-src-6.8.3.tar.xz
```
You can check dependencies at $HOME/embedded/RPi5Qt6.8-64GUI/qt6/src/qtdeclarative-everywhere-src-6.8.3/dependencies.yaml and $HOME/embedded/RPi5Qt6.8-64GUI/qt6/src/qtshadertools-everywhere-src-6.8.3/dependencies.yaml Make sure required modules should be built and installed first.

### Build the modules for host
```
cd $HOME/embedded/RPi5Qt6.8-64GUI/qt6/host-build
rm -rf *
$HOME/embedded/RPi5Qt6.8-64GUI/qt6/host/bin/qt-configure-module ../src/qtshadertools-everywhere-src-6.8.3
cmake --build . --parallel $(nproc)
cmake --install .
rm -rf *
$HOME/embedded/RPi5Qt6.8-64GUI/qt6/host/bin/qt-configure-module ../src/qtdeclarative-everywhere-src-6.8.3
cmake --build . --parallel $(nproc)
cmake --install .
```
### Build the modules for rpi
```
cd $HOME/embedded/RPi5Qt6.8-64GUI/qt6/pi-build
rm -rf *
$HOME/embedded/RPi5Qt6.8-64GUI/qt6/pi/bin/qt-configure-module ../src/qtshadertools-everywhere-src-6.8.3
cmake --build . --parallel $(nproc)
cmake --install .
rm -rf *
$HOME/embedded/RPi5Qt6.8-64GUI/qt6/pi/bin/qt-configure-module ../src/qtdeclarative-everywhere-src-6.8.3
cmake --build . --parallel $(nproc)
cmake --install .
```
Send the binaries to rpi. You should modify the following commands to your needs.
```
rsync -avz --rsync-path="sudo rsync" $HOME/embedded/RPi5Qt6.8-64GUI/qt6/pi/* pi@192.168.1.121:/usr/local/qt6
```

