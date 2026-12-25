Syncronize rootfs
=================

RASPBIAN_ROOTFS should point to the local directory which contains all the libraries and includes from the target raspi.
Get them with:

 mkdir --parents $HOME/rpi/rootfs
 rsync -vR --progress -rl --delete-after --safe-links pi@192.168.1.PI:/{lib,usr,opt/vc} $HOME/rpi/rootfs

Then RASPBIAN_ROOTFS=$HOME/rpi/rootfs


Build
=====

Based on:

 https://gitlab.linphone.org/BC/public/linphone-cmake-builder/blob/master/toolchains/toolchain-raspberry.cmake

Updated version:

 https://github.com/Pro/raspi-toolchain/blob/master/Toolchain-rpi.cmake

**Requirements**

Before execute cmake please make sure that you have defined the following env variables,

RASPBIAN_ROOTFS: RASPBIAN_ROOTFS environment variable to point to the raspbian rootfs
RASPBERRY_VERSION:Raspberry version (If not defined, it sets 1 by default)


Example:

```
export RASPBIAN_ROOTFS=$HOME/rpi/rootfs
export RASPBERRY_VERSION=1
```

Also it has to have Rasberry PI toolchain installed (go to https://github.com/Pro/raspi-toolchain for more information) and defined in the PATH

Example,

 export PATH=/opt/cross-pi-gcc/bin:/opt/cross-pi-gcc/libexec/gcc/arm-linux-gnueabihf/8.3.0:$PATH
 
Build 3rdparty libraries

 bash build_gcc.sh rpi
 
Launch cmake with toolchain

Release

 cmake -Bbuild/rpi/Release -DCMAKE_BUILD_TYPE=Release -DCMAKE_TOOLCHAIN_FILE=toolchain-rpi.cmake

Debug 

 cmake -Bbuild/rpi/Debug -DCMAKE_BUILD_TYPE=Debug -DCMAKE_TOOLCHAIN_FILE=toolchain-rpi.cmake


