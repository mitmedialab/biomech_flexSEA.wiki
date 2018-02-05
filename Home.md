# flexSEA-Rigid Quick Start Guide
**Maintainer:** Tony Shu tonyshu@mit.edu

flexSEA-Rigid is a combined system of flexSEA-Execute and flexSEA-Manage on a single board. This guide is provided to give the user an overview of how code flows when executing a user-defined program on flexSEA-Manage.

## Hardware vs. Firmware

All functionality of the board (RS-485, i2c, LEDs, etc.) has associated hardware which is visible on the PCB. This flexSEA repository contains the firmware instructions (drivers) for the flexSEA-Manage portion while also holding a few additional user-defined programs.

Most recent hardware specs for the individual components may be found [here](http://flexsea.media.mit.edu/hardware/). 

### What does this mean for the user?

It is not necessary to touch or even understand the vast majority of the code in the repository! As long as the hardware doesn't change, the drivers themselves do not need updating. Additionally, while drivers may have thousands of lines of code running in the background, they will provide the user with a human-readable public interface to interact with the hardware. For our applications, flexsea-projects/ActPack provides the interfaces required to communicate sensor and motor data. While we have the ability to reprogram flexSEA-Manage, flexSEA-Execute handled completely by Dephy, Inc. Additional functionality beyond ActPack requires coordination with them.

Thus, user-defined programs are mostly written in `/flexsea-projects` and will probably #include ActPack headers.

## The main loop

Once the repository is compiled into binary and flashed onto the flexSEA-Rigid board, the board will initiate the `/src/main.c` loop each time it powers on. 
