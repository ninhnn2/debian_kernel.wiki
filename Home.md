Welcome to the debian_kernel wiki!

### Build Linux kernel for Tinker Board R2.0


#### 1. Install the build tools
Must to check the python version default to compile Linux kernel for Tinker Board R2.0, we need is Python2.x by default.

```shell
# sudo apt-get install git-core gitk git-gui gcc-arm-linux-gnueabihf device-tree-compiler gcc-aarch64-linux-gnu mtools parted libssl-dev

# sudo apt install gcc-arm-linux-gnueabihf g++-arm-linux-gnueabihf
```

#### 2. Build Linux kernel

```shell
# git clone https://github.com/ninhnn2/debian_kernel.git
# cd debian_kernel/
# make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- miniarm-rk3288_defconfig
# make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- -j8


```
