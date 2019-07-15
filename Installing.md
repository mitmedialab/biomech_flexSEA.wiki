JF's original installation and build instructions can be found [here](https://www.evernote.com/shard/s316/sh/c3ee9653-a7fe-4f2c-929a-bc3ec9da1ea4/dab70df06b6f25d2) and [here](https://www.evernote.com/shard/s316/sh/94bd1b4b-3c1e-4715-8cad-be7fff58519a/16fa42d165fb3876).

## Windows
1. Download MCU C/C++ Eclipse: https://github.com/gnu-mcu-eclipse/org.eclipse.epp.packages/releases/
> Select the appropriate 64-bit version for Windows
> Shorten the path name when extracting Eclipse or else there will be an error
2. Install Java JRE 64-bit: http://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html
3. Install git: https://git-scm.com/downloads
> Optional: install sublime text for ease of editing: https://www.sublimetext.com/
>> Optional: install Sourcetree for GUI-based git: https://www.sourcetreeapp.com/
4. Clone desired repo somewhere onto your pc. Check out the master branch with `git checkout master` using either the terminal or a GUI-based git interface. Check out the submodules with `git submodule update --init`. There are five: flexsea-system, flexsea-projects, flexsea-comm, flexsea-shared, and biomech_biomech-config.
5. Install ARM build tools: https://launchpad.net/gcc-arm-embedded/+download
> "gcc-arm-none-eabi-5_4-2016q3-20160926-win32.exe" or more current 32-bit version
>> Run the installer, and save the path for future reference (e.g. C:\Program Files (x86)\GNU Tools ARM Embedded\5.4 2016q3). Do **NOT** add path to environment variables.
6. Confirm your installation by navigating to C:\Program Files (x86)\GNU Tools ARM Embedded\5.4 2016q3\bin, then run `$ arm-none-eabi-gcc.exe --version`
7. Install Windows Build Tools: https://sourceforge.net/projects/gnuarmeclipse/files/Build%20Tools/
> Select the 64-bit setup.exe
8. Open Eclipse, select/create a workspace area, and File->Import->General->Existing projects into workspace
9. Build as Debug mode
> Build as Release when you no longer need to touch the code

## GNU/Linux
1. Download MCU C/C++ Eclipse: https://github.com/gnu-mcu-eclipse/org.eclipse.epp.packages/releases/
> Select the appropriate version for your system
2. Install ARM build tools: https://launchpad.net/gcc-arm-embedded/+download
> Select the 32-bit version for Linux and follow on-site instructions

> Alternatively, https://launchpad.net/~team-gcc-arm-embedded/+archive/ubuntu/ppa has instructions to install the toolchain from PPA. Just run the following commands:

`$ sudo add-apt-repository ppa:team-gcc-arm-embedded/ppa`

`$ sudo apt-get update`

`$ sudo apt-get install gcc-arm-embedded`

3. Proceed normally with cloning repo and adding project to Eclipse

## Dan's Linux Install Instructions *Enables use of latest x64 MCU Eclipse with latest ARM toolchain*
1. For toolchain install, follow the instructions here: https://gnu-mcu-eclipse.github.io/install/ . This involves installing the nodejs package manager npm, followed by xpm as described in toolchain install. Detailed toolchain installation: https://gnu-mcu-eclipse.github.io/toolchain/arm/install/.
2. Clone this repo (biomech_flexSEA) project somewhere on your computer. 
3. Download the latest x64 GNU MCU Eclipse: https://github.com/gnu-mcu-eclipse/org.eclipse.epp.packages/releases/ . Extract the files into a new folder. Open the executable file *eclipse* to run eclipse. This will require Java JRE which can be installed using: `$ sudo apt-get install openjdk-11-jre` or current equivalent.  Upon opening, create a workspace and set that workspace to default if you don't want to both picking it every time. Click *open workbench* to get to the standard usable Eclipse view. 
4. Import the biomech_flexsea project as an existing eclipse project under the *general* tab. 
5. Make the project by pressing the hammer (debug mode build). 
6. If you want, you can make an alias or link the eclipse executable to a shortcut. 
