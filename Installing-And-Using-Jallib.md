# Introduction

This page describes how to install jallib on your computer and how to use it to get a program running on a PIC12F675. For this you need the following:

* Installation of Jallib on your computer
* Installation of the MPLABX IPE programmer software
* A breadboard with a PIC12F675, 1 LED, 1 resistor of 2.2 kOhm and 1 resistor of 33 kOhm
* A datasheet of this PIC. Download it from the [PIC Datasheet for 12F675](https://www.microchip.com/wwwproducts/en/PIC12F675)
* A +5V Volt power supply
* A programmer. For this introduction we use the [Microchip PicKit3](https://www.microchip.com/Developmenttools/ProductDetails/PG164130)
* Software for programming you PIC. This can best be done using [MPLABX](https://www.microchip.com/mplab/mplab-x-ide) that can be downloaded from Microchip.

## JAL documentation
If you immediately want to dive into a more detailed description of how to use JAL have a look at the following tutorials:
* The [jallib starters guide](http://www.justanotherlanguage.org/sites/default/files/jallib_files/jallib%20starters%20guide_v101.pdf) or
* The more detailed [jallib tutorial book](http://www.justanotherlanguage.org/sites/default/files/jallib_files/Tutorial_Book_0.4.pdf)

You may also try these books for getting started with JAL:
* [Microcontrollers programmeren](https://www.elektor.nl/microcontrollers-programmeren). Currently only available in Dutch
* [PIC Microcontrollers](https://www.elektor.nl/pic-microcontrollers-nl). Available in Dutch, English. This book is based on JAL but uses some customized libraries. 

## JAL Editor
In order to make JAL programming easier, it is recommend to use Visual Studio Code as JAL editor together with the [JAL VS Code extension](https://github.com/jallib/jallib/wiki/Installing-the-JAL-Visual-Studio-Code-extension).

# Installing jallib on your computer
For this installation no install program is used so that it works both for Winows and Linux machines. Start with downloading the latest stable Jallib release from the [Just Another JAL Website](http://justanotherlanguage.org/downloads) and unzip the zip-file. The location to unzip is not important.

For programming your PIC you have 2 options:
1. Use the free PicKit3 software. It works fine but does not support newer PIC versions.
2. Use the free MPLABX programmer software IPE from [Microchip](https://www.microchip.com/mplab/mplab-x-ide). You do not need to install the whole MPLABX IDE, only the IPE. 

# Compiling a JAL sample program
We use an existing sample program from the Jallib installation, a blink-a-led program. A JAL program can be created with any plain text editor. A special JAL editor for Windows is provided in the package called 'JALEdit' which can also be used for that purpose. For creating a runnable JAL program on your PIC you need at least the following files:
1. A device file containing all registers of your PIC. The name of the device file is the same as the type of your PIC. This device file also includes some other files which are needed by the compiler.
1. Your JAL program. For this introduction we use a blink-a-led program for a PIC12F675. Copy the led blink sample called '12f675_blink_intosc.jal' from 'Jallib\sample' to your working directory. Use your editor to open this file and have a look. What you will see is the following:
* Some introduction text in comments
* Include of a device file for the pic12f675
* Some information for the compiler (pragmas)
* A call to a function that sets all pins of the PIC to digital_io instead of the default analogue setting
* Some pin definitions for the LED connected to the PIC
* A main program that lets the LED blink

Compile this program using the jalv2 compiler. Depending on the platform you need to use a different name:
* For Windows use jalv2 for a 32-bit OS or jalv2_64 for a 64-bit OS
* For Linux use jalv2-i686 for a 32-bit OS or jalv2-x86-64 for a 64-bit OS

Assuming the 32-bit Windows version and having unzipped your Jallib zipfile under C:\Jallib, compile your program as follows: 
* c:\Jallib\compiler\jalv2 12f675_blink_intosc.jal -s "c:\Jallib\lib"
* If you use JALEDit you should configure it as follows under 'Tools-->Environment Options': 'C:\Jallib\lib' for the path to Jallib so it can find the device files and 'C:\Jallib\compiler\jalv2.exe' for the path to the compiler.

The -s option with the path given after that is for the compiler to know where it can find devices files and - if needed - additional libraries. The compiler will generate various output files. For programming your PIC you need the so called Intel hexfile '12f675_blink_intosc.hex'.

# Running the JAL program on your PIC
When using a breadboard, make the following connections to your PIC:
* Power Supply +5V to pin 1 (VDD)
* Power Supply ground to pin 8 (VSS)
* Resistor 33 kOhm to pin 4 (MCLR) and the other end of the resistor the +5V
* Resistor 2.2 kOhm to pin 7 and the other end of the resistor to the Anode of the LED. Connect the Cathode of the LED to ground

Now perform the following steps:
* Connect the programmer to the breadboard. See the manual of the PicKit3 on how to connect it
* Power up the breadboard using your +5V Power Supply
* Start the MPLABX IPE programming software
* Select the PIC12F675 PIC and press 'Connect'. The programmer will now verify if the correct PIC is connected to the programmer
* If connection is successfull load the Intel Hex file '12f675_blink_intosc.hex' into the programmer
* Press 'Program'. This will program your PIC and will start the execution of the program

If all went OK you should see your LED blinking. **If so, great job!** 

You made your first steps and you are now able to create your own PIC projects. You can make use of all sample programs and libraries provided by Jallib.

The following documentation is useful for this purpose, all to be found in the compiler directory:
* jalv2.pdf: Description of the JAL programming language
* jalv2opt.pdf: Description of compiler options, e.g. usable for code optimization
* jalv2pragma.pdf: Description of compiler directives needed for the compiler, the pragmas




 





