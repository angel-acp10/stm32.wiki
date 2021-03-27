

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

