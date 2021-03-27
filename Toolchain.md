# Build process
The build process for embedded systems is the transformation which starts with a high level source code as "C" and ends with a binary file which can be executed in the embedded system. The following diagram shows the entire process:

![image](https://user-images.githubusercontent.com/60840458/112687584-fa81e000-8e77-11eb-905c-25f08a46a2f3.png)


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

# Build

## Options Controlling the Kind of Output

All the compiler output options can be found in section [3.2 Options Controlling the Kind of Output](https://gcc.gnu.org/onlinedocs/gcc-9.3.0/gcc/Overall-Options.html#Overall-Options) of the GCC compiler. Some important build options are attached below:
* -c

    Compile or assemble the source files, but do not link. The linking stage simply is not done. The ultimate output is in the form of an object file for each source file.

* -S

    Stop after the stage of compilation proper; do not assemble. The output is in the form of an assembler code file for each non-assembler input file specified.


* -o _file_

    Place output in file file. This applies to whatever sort of output is being produced, whether it be an executable file, an object file, an assembler file or preprocessed C code. 

## "C" std option
The desired "C" language standard can be selected with this option ([3.4 Options Controlling C Dialect](https://gcc.gnu.org/onlinedocs/gcc/C-Dialect-Options.html)):

* -std=

    Determine the language standard. See Language Standards Supported by GCC, for details of these standard versions. This option is currently only supported when compiling C or C++. 

## Optimization options

These options control various sorts of optimizations. ([3.11 Options That Control Optimization](https://gcc.gnu.org/onlinedocs/gcc/Optimize-Options.html))

Without any optimization option, the compiler’s goal is to reduce the cost of compilation and to make debugging produce the expected results. Statements are independent: if you stop the program with a breakpoint between statements, you can then assign a new value to any variable or change the program counter to any other statement in the function and get exactly the results you expect from the source code.

Turning on optimization flags makes the compiler attempt to improve the performance and/or code size at the expense of compilation time and possibly the ability to debug the program.

The compiler performs optimization based on the knowledge it has of the program. Compiling multiple files at once to a single output file mode allows the compiler to use information gained from all of the files when compiling each of them. 


## Machine-Dependent Options (ARM)

All the compiler machine dependant options can be found in section [3.18.5 ARM Options](https://gcc.gnu.org/onlinedocs/gcc-9.3.0/gcc/ARM-Options.html#ARM-Options) of the GCC compiler. Some important options are attached below:

* -march=name[+extension…]

    This specifies the name of the target ARM architecture. GCC uses this name to determine what kind of instructions it can emit when generating assembly code. This option can be used in conjunction with or instead of the -mcpu= option.

    Permissible names are: ‘armv4t’, ‘armv5t’, ‘armv5te’, ‘armv6’, ‘armv6j’, ‘armv6k’, ‘armv6kz’, ‘armv6t2’, ‘armv6z’, ‘armv6zk’, ‘armv7’, ‘armv7-a’, ‘armv7ve’, ‘armv8-a’, ‘armv8.1-a’, ‘armv8.2-a’, ‘armv8.3-a’, ‘armv8.4-a’, ‘armv8.5-a’, ‘armv7-r’, ‘armv8-r’, ‘armv6-m’, ‘armv6s-m’, ‘armv7-m’, ‘armv7e-m’, ‘armv8-m.base’, ‘armv8-m.main’, ‘iwmmxt’ and ‘iwmmxt2’. 

* -mcpu=name[+extension…]

    This specifies the name of the target ARM processor. GCC uses this name to derive the name of the target ARM architecture (as if specified by -march) and the ARM processor type for which to tune for performance (as if specified by -mtune). Where this option is used in conjunction with -march or -mtune, those options take precedence over the appropriate part of this option.

    Permissible names are: ‘arm7tdmi’, ‘arm7tdmi-s’, ‘arm710t’, ‘arm720t’, ‘arm740t’, ‘strongarm’, ‘strongarm110’, ‘strongarm1100’, 0‘strongarm1110’, ‘arm8’, ‘arm810’, ‘arm9’, ‘arm9e’, ‘arm920’, ‘arm920t’, ‘arm922t’, ‘arm946e-s’, ‘arm966e-s’, ‘arm968e-s’, ‘arm926ej-s’, ‘arm940t’, ‘arm9tdmi’, ‘arm10tdmi’, ‘arm1020t’, ‘arm1026ej-s’, ‘arm10e’, ‘arm1020e’, ‘arm1022e’, ‘arm1136j-s’, ‘arm1136jf-s’, ‘mpcore’, ‘mpcorenovfp’, ‘arm1156t2-s’, ‘arm1156t2f-s’, ‘arm1176jz-s’, ‘arm1176jzf-s’, ‘generic-armv7-a’, ‘cortex-a5’, ‘cortex-a7’, ‘cortex-a8’, ‘cortex-a9’, ‘cortex-a12’, ‘cortex-a15’, ‘cortex-a17’, ‘cortex-a32’, ‘cortex-a35’, ‘cortex-a53’, ‘cortex-a55’, ‘cortex-a57’, ‘cortex-a72’, ‘cortex-a73’, ‘cortex-a75’, ‘cortex-a76’, ‘ares’, ‘cortex-r4’, ‘cortex-r4f’, ‘cortex-r5’, ‘cortex-r7’, ‘cortex-r8’, ‘cortex-r52’, ‘cortex-m0’, ‘cortex-m0plus’, ‘cortex-m1’, ‘cortex-m3’, ‘cortex-m4’, ‘cortex-m7’, ‘cortex-m23’, ‘cortex-m33’, ‘cortex-m1.small-multiply’, ‘cortex-m0.small-multiply’, ‘cortex-m0plus.small-multiply’, ‘exynos-m1’, ‘marvell-pj4’, ‘neoverse-n1’, ‘xscale’, ‘iwmmxt’, ‘iwmmxt2’, ‘ep9312’, ‘fa526’, ‘fa626’, ‘fa606te’, ‘fa626te’, ‘fmp626’, ‘fa726te’, ‘xgene1’. 

    Many of the supported CPUs implement optional architectural extensions:
    * ‘+nodsp’
    * ‘+nofp’
    * ‘+nofp.dp’
    * ‘+nosimd’
    * ‘+crypto’

* -mthumb
* -marm

    Select between generating code that executes in ARM and Thumb states. The default for most configurations is to generate code that executes in ARM state.
    

## Usage examples

The following command compiles upto .o files, but doesn't generate a linkable file (-c option). It also specifies the used cpu (-mcpu option), as well as the ouput file (-o output).

    arm-none-eabi-gcc -c -mcpu=cortex-m4 main.c -o main.o

The following command compiles upto .o files, but doesn't generate a linkable file (-c option). It also specifies the used cpu (-mcpu option), as well as the ouput file (-o output). Uses thumb state (-mthumb option).

    arm-none-eabi-gcc -c -mcpu=cortex-m4 -mthumb main.c -o main.o

The following command compiles upto .s files. It also specifies the used cpu (-mcpu option), as well as the ouput file (-o output). Uses thumb state (-mthumb option).

    arm-none-eabi-gcc -S -mcpu=cortex-m4 -mthumb main.c -o main.s
