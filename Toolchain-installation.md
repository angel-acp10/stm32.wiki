# Ubuntu installation

There are no longer updated repositories, so the toolchain will be manually installed and downloaded from the [Arm webpage](https://developer.arm.com/tools-and-software/open-source-software/developer-tools/gnu-toolchain/gnu-rm/downloads). 

Download the "Linux x86_64 Tarball" file and uncompress it to a folder like "/usr/share/"

    sudo tar xjf gcc-arm-none-eabi-10-2020-q4-major-x86_64-linux.tar.bz2 -C /usr/share/

Create links to a path already contained in the $PATH (like "/usr/bin/"), so that binaries are accessible system-wide:

    sudo ln -s /usr/share/gcc-arm-none-eabi-10-2020-q4-major/bin/arm-none-eabi-gcc /usr/bin/arm-none-eabi-gcc 
    sudo ln -s /usr/share/gcc-arm-none-eabi-10-2020-q4-major/bin/arm-none-eabi-g++ /usr/bin/arm-none-eabi-g++
    sudo ln -s /usr/share/gcc-arm-none-eabi-10-2020-q4-major/bin/arm-none-eabi-gdb /usr/bin/arm-none-eabi-gdb
    sudo ln -s /usr/share/gcc-arm-none-eabi-10-2020-q4-major/bin/arm-none-eabi-size /usr/bin/arm-none-eabi-size

Alternatively "/usr/share/gcc-arm-none-eabi-10-2020-q4-major/bin" can also be directly included to the $PATH.

Check if it works

    arm-none-eabi-gcc --version
    arm-none-eabi-g++ --version
    arm-none-eabi-gdb --version
    arm-none-eabi-size --version

A necessary dependency to be installed might be:

    sudo apt-get install libncurses-dev

The toolchain may try to use "libncurses.so.5" instead of the installed "libncurses.so.6". This can be fixed by creating a link named "libncurses.so.5" which points to "libncurses.so.6".

    sudo ln -s /usr/lib/x86_64-linux-gnu/libncurses.so.6 /usr/lib/x86_64-linux-gnu/libncurses.so.5

Same for the "libtinfo.so.5" case:

    sudo ln -s /usr/lib/x86_64-linux-gnu/libtinfo.so.6 /usr/lib/x86_64-linux-gnu/libtinfo.so.5

[AskUbuntu Forum - How to install arm-none-eabi-gdb on ubuntu 20.04](https://askubuntu.com/questions/1243252/how-to-install-arm-none-eabi-gdb-on-ubuntu-20-04-lts-focal-fossa)