Welcome to the debian_kernel wiki!

### Build Linux kernel for Tinker Board R2.0


#### 1. Install the build tools
Must to check the python version default to compile Linux kernel for Tinker Board R2.0, we need the Python version 2.x.
Must compile Linux kernel with gcc compiler version 7.5 (not use gcc with version greater than 8) and you can download here
- https://releases.linaro.org/components/toolchain/binaries/7.5-2019.12/arm-linux-gnueabihf/gcc-linaro-7.5.0-2019.12-x86_64_arm-linux-gnueabihf.tar.xz.

```shell
# sudo apt-get install git-core gitk git-gui gcc-arm-linux-gnueabihf device-tree-compiler gcc-aarch64-linux-gnu mtools parted libssl-dev

# sudo apt install gcc-arm-linux-gnueabihf g++-arm-linux-gnueabihf
```

#### 2. Build Linux kernel

```shell
# git clone https://github.com/ninhnn2/debian_kernel.git
# cd debian_kernel/
# make ARCH=arm CROSS_COMPILE=/opt/gcc-linaro-7.5.0-2019.12-x86_64_arm-linux-gnueabihf/bin/arm-linux-gnueabihf- miniarm-rk3288_defconfig
# make ARCH=arm CROSS_COMPILE=/opt/gcc-linaro-7.5.0-2019.12-x86_64_arm-linux-gnueabihf/bin/arm-linux-gnueabihf- -j8


```
