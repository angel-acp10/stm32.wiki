# Analyzing relocatable obj files
An object file with an extension ".o" is a relocatable obj file. That is an assembler file that contains all the instructions and data of a program, but where memory addresses are still not allocated according to the final target (embedded system). 

* arm-none-eabi-objdump

    Displays information about one or more object files. The options control what particular information to display. Some options can be found below:

  * -h

    Displays the contents of the section headers.

  * -d

    Displays assembler content of executable sections.

  * -D

    Displays assembler content of all sections. This command will treat data sections (non executable sections) as assembly codes, which doesn't make sense.

  * -s
    
    Display full contents of all sections requested. 



## Usage examples

* arm-none-eabi-objdump -h main.o

```
main.o:     file format elf32-littlearm

Sections:
Idx Name          Size      VMA       LMA       File off  Algn
  0 .text         000004f4  00000000  00000000  00000034  2**2
                  CONTENTS, ALLOC, LOAD, RELOC, READONLY, CODE
  1 .data         00000001  00000000  00000000  00000528  2**0
                  CONTENTS, ALLOC, LOAD, DATA
  2 .bss          00000054  00000000  00000000  0000052c  2**2
                  ALLOC
  3 .rodata       00000045  00000000  00000000  0000052c  2**2
                  CONTENTS, ALLOC, LOAD, READONLY, DATA
  4 .comment      0000004e  00000000  00000000  00000571  2**0
                  CONTENTS, READONLY
  5 .ARM.attributes 0000002e  00000000  00000000  000005bf  2**0
                  CONTENTS, READONLY
```

* arm-none-eabi-objdump -d main.o > main_log

```
Will display the assembler content of executable sections in the "main_log" file.
```

* arm-none-eabi-objdump -D main.o > main_log

```
Same as the previous command, but it will disassemble all sections.
```

* arm-none-eabi-objdump -s main.o

```
Will display the contents of all the sections of main.o. Code will operate over some data.
```

# Code and data of a program
A program is a collection of code and data. The possible sections of a program are listed below:

* .data

    Contains initialized data. (RAM)

* .rodata

    Read only data, that is data which is constant. (ROM)

* .bss

    Contains data which is initialized. (RAM)

* .text

    Contains the instructions of the program. (ROM)

* user defined sections

    It can be on both, read only memory or RAM, depends on the user intention. (ROM or RAM)

* some special sections

    Special sections created by the compiler. (ROM)


# Different data and sections of a program

| Variable (data)             | LOAD time | RUN time   | Section | Note                                                                     |
|-----------------------------|-----------|------------|---------|--------------------------------------------------------------------------|
| Global initialized          | FLASH     | RAM        | .data   | Should be copied from FLASH to RAM by startup code                       |
| Global uninitialized        | ----      | RAM        | .bss    | Startup code reserves space for this data in RAM and initializes to zero |
| Global static initialized   | FLASH     | RAM        | .data   | Should be copied from FLASH to RAM by startup code                       |
| Global static uninitialized | ----      | RAM        | .bss    | Startup code reserves space for this data in RAM and initializes to zero |
| Local initialized           | ----      | STACK(RAM) | ----    | Consumed at run time                                                     |
| Local uninitialized         | ----      | STACK(RAM) | ----    | Consumed at run time                                                     |
| Local static initialized    | FLASH     | RAM        | .data   | Should be copied from FLASH to RAM by startup code                       |
| Local static uninitialized  | ----      | RAM        | .bss    | Startup code reserves space for this data in RAM and initializes to zero |
| All global const            | FLASH     | ----       | .rodata |                                                                          |
| All local const             | ----      | STACK(RAM) | ----    | Treated as locals                                                        |

