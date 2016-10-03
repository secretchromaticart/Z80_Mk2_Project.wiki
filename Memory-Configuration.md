## Memory Modes

One extra bit is provided in an onboard MMU to provide an extra address line (A16) and a further bit to control the ROM masking the lower 32kb of RAM. Using only one IC for the RAM, this seems to be the simplest and most efficient way of paging the RAM.

MMU Bit 0 - controls ROM masking
MMU Bit 1 - controls address line A16

### Mode 0
ROM at 0x00000 - 0x07FFF
RAM at 0x08000 - 0x0FFFF
This will be used for startup, containing the serial monitor. A routine will also be included to copy the monitor to an address in RAM, so the monitor can be used to switch memory modes.

### Mode 1
RAM at 0x00000 - 0x0FFFF
All RAM no paging.

### Mode 2
ROM at 0x00000 - 0x07FFF
RAM at 0x18000 - 0x1FFFF
ROM with upper 32kb of RAM on second page.

### Mode 3
RAM at 0x00000 - 0x07FFF and 0x18000 - 0x1FFFF
Top 32kb of RAM has been paged out.


