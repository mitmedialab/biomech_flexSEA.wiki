# flexSEA-Rigid Quick Start Guide
**Maintainer:** Tony Shu tonyshu@mit.edu

flexSEA-Rigid is a combined system of flexSEA-Execute (aka Power) and flexSEA-Manage (aka Logic) on a single board. This guide is provided to give the user an overview of how code flows when executing a user-defined program on flexSEA-Manage.

## 1. Hardware vs. Firmware

All functionality of the board (RS-485, i2c, LEDs, etc.) has associated hardware which is visible on the PCB. This flexSEA repository contains the firmware instructions (drivers) for the flexSEA-Manage portion while also holding a few additional user-defined programs. While we have the ability to reprogram flexSEA-Manage, flexSEA-Execute is handled completely by Dephy, Inc. For clarity, firmware which applies to flexSEA-Rigid should also be compatible with Manage + Execute.

Most recent hardware specs for the individual components may be found in the /schematics folder on the **master** branch.
Official, but outdated info can be found [here](http://flexsea.media.mit.edu/hardware/). 

### What does this mean for the user?

It is not necessary to touch or even understand the vast majority of the code in the repository! Additionally, while drivers may have thousands of lines of code running in the background, they will provide the user with a human-readable public interface to interact with the hardware. For our applications, `flexsea-projects/ActPack` provides the interfaces required to communicate sensor and motor data. Additional functionality beyond ActPack requires coordination with Dephy, Inc.

Thus, user-defined programs are mostly written in `/flexsea-projects` and will probably #include ActPack headers.

## 2. main.c
Before anything is compiled, preprocessor settings can be adjusted through `.cproject` or within Eclipse:
>Project
>>Properties
>>>C/C++ Build
>>>>Settings
>>>>>Cross ARM C Compiler
>>>>>>Preprocessor

Make sure HW_NOT_BIOMECH is changed to HW_BIOMECH.

Once the repository is compiled into binary and [flashed](https://github.com/mitmedialab/biomech_flexSEA/wiki/Flashing-flexSEA-Manage) onto the flexSEA-Rigid board, the board will initiate at `/src/main.c` each time it powers on. After reading this entire section, you should have a good idea of how flexSEA-Manage operates.

**Hint:** You can trace the origin of a function or define by CTRL-clicking it within Eclipse.

### Important #includes in main.c
##### /inc/main_fsm.h
This header and corresponding .c file contain 10 functions (JF calls them finite state machines (FSMs)) that time share within the main while loop which runs every 100 us. Each FSM is run once every 10 periods for once per millisecond execution. `mainFSM4()` and `mainFSM8()` contain user-written functions which are meant to run once per millisecond.  Additionally, there is a `mainFSM10kHz()` function which runs once per 100 us. This function handles all data unpacking from various ports.

##### /flexsea-projects/inc/user-mn.h
This header specifies the active project and its required hardware components. Some projects may have subprojects which generally distinguish how one master will handle multiple slaves. To add your project, first #define it by assigning a unique number not taken by another project, then set it as the ACTIVE_PROJECT. Next, add an #if guard and specify which hardware components are required. Finally, user-mn.c also has `init_user()`, `user_fsm_1()`, and `user_fsm_2()` functions which need to be updated to include the new project. `user_fsm_1()` generally contains high level controls while `user_fsm_2()` handles data comms. We will generally leave `user_fsm_2()' untouched to facilitate execute to manage serial transfers. user-mc.c may also require additional #include statements from the appropriate `/flexsea-projects` user-defined folder.

##### /inc/flexsea_board.h
Specifies slave buses and number of slaves. The corresponding .c file sets board ID. If you're using multiple Manage boards which need to address each other, it will be necessary to change the ID for each in the .c before compiling and flashing. Ignore all BILATERAL_MASTER and BILATERAL_SLAVE flags. Those are leftover from Dephy's projects.

##### /flexsea-system/inc/flexsea_system.h
This is the glue of flexSEA. It specifies the entire serial communication and message passing framework between masters and slaves, also known as the payload system. If you'd like a more in-depth understanding of how it works, feel free to talk to me about it. The details are not important for most. The following diagram provided by JF shows message passing on a high level:

[<img src="https://imgur.com/EpBPxfn.png">](https://imgur.com/EpBPxfn.png)

##### /flexsea-system/inc/flexsea_global_structs.h
The vast majority of data structures used by flexSEA are defined here. Project specific data structures may be added in their respective local folders, but structures shared by manage and execute can be found here.

### The main() function
The `main()` function contains several initialization functions followed by an infinite while loop which runs the FSMs [mentioned earlier](https://github.com/mitmedialab/biomech_flexSEA/wiki/Home/_edit#incmain_fsmh) in `/inc/main_fsm.h`.

##### init_flexsea_payload_ptr()
Initializes a 2D array of function pointers corresponding to the system's serial communication functions which flexSEA indexes into by parsing rx packets collected during `mainFSM10kHz()`. Within, many payload initialization functions are called, including `init_flexsea_payload_ptr_user()` found in `/flexsea-projects/src/flexsea_cmd_user.c`. Any custom rx/tx commands used in your personal project will need to be included in the function pointer array via `init_flexsea_payload_ptr_user()`.

##### init_peripherals()
Starts various timers and hardware drivers specified earlier in `/flexsea-projects/inc/user-mn.h`. Note that RS-485 protocols are always initialized regardless of how the USE_RS485 flag is set.

##### initializeGlobalStructs()
All encoder angles and velocities for each of the attached executes can be accessed at any time through global variables.

##### flexsea_start_receiving_from_master()
Opens SPI port to receive from the board's master. 

##### init_user()
Runs user project-specific initialization procedure specified earlier in `/flexsea-projects/inc/user-mn.h`.

## 3. User Projects (toDo)
To define or know what's in Offsets (sets of data sent out). ActPack/src/Cmd-ActPack.c

To output a variable (ie to fprintf) to genVar[10]
Rigid1.mn.genVar[0] = fsm1State. 
The rigid1.mn.genVar is defined in flexsea-projects/inc/flexsea_user_structs.h 
