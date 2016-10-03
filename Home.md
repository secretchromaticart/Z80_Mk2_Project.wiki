# Welcome to the Z80_Mk2_Project wiki!

## Project Description
A simple Z80 homebrew project: I know there are a lot of designs around, but I wanted to create one of my own rather than copy someone else's as a kind of intellectual exercise. That said, I have drawn a lot from other projects I've found. The basic specifications are:
* Z80 running at 4Mhz
* 32kb of ROM at 0x0000 to 0x7FFF and 32kb of RAM at 0x8000 to 0xFFFF
* Memory configuration to be able to switch to all RAM (64kb)
* Some RAM to be paged, so RAM can be expanded
* UART
* 8-bit Output Port driving LEDs, for debugging
* Basic Monitor Program

The plan is to allow for the possible future expansions:
* IDE interface to hard drive
* Able to run a basic OS (maybe CP/M?)
* Connect to internet via Arduino Ethernet Shield?

Source code for the monitor and design details will be stored in this repository and wiki. Should allow me to keep a track on how the thing works!

