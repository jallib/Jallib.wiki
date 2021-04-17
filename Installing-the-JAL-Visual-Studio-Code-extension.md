# Introduction
There is a Visual Studio Code extension for JAL which includes JAL syntax highlighting which makes JAL programming easier. 

Visual Studio Code runs on different platforms like Windows and Linux.

# Downloading the VS Code JAL extension
You can download the VS Code JAL extension from the VS Code extension market place.

The steps are as follows:
* From View --> Extensions open the extensions bar which will appear bar on the left
* Type ‘jal’ in the search bar and you will find the JAL extension
* Install the extension
* Select Terminal --> Configure Tasks
* In the tasks.json file replace the example by the contents of the file ‘tasks.json’ by the contents of [this json file](https://github.com/jallib/jallib/blob/master/tools/VS%20Code%20tasks.json)

# Configuring the JAL extension
Perform the following steps:
* On the installed plug-in click on the ‘manage’ (or configuration) wheel
* Select Extension Settings
* Set the paths to the JAL documentation, the JAL compiler, the JAL libraries and programmer (if present)

# Activating the compiler
You can set the default build task to run the compiler under Terminal --> Configure Default Build Task

The compiler can be activated by: 
* Terminal --> Run Task … and selecting the task Compile JAL File
* Terminal--> Run Build Task 
* Ctrl-shift-B

**If you have more files open, always activate the compiler form the main program.**

The compiler output appears at the bottom of the screen in a terminal window. 

If a compiler error occurs you can jump to that error in the Editor by pressing ctrl-click

# JAL VS Code extension features

## Features that work well
* Syntax Highlighting
* Fast opening and saving of files irrespective of the size.
* Linux and Windows support
* Code folding
* Auto completion ( More work needs to be done to have functions/procedures included from include files)
* Code Snippets ( Only very few are added, but not very difficult to add)
* Compiling to Hex file
* Ctrl-Click to go to error line ( It doesn't go automatically)
* Searching/Replacing any word within files and across folder
* Direct Github Push/Pull/Diff other commands
* Side by side View and file comparison
* Theme selection/switching
* Folder/explorer view

## Some of the main features not in the extension
* Code Explorer for include files,procedures,functions,variables,constants,aliases
* Opening include files with Ctrl-Enter
* Auto Backup with time stamp/compilation
* Backup project as zip file
* Go to error line after compilation 
* Running programmer on successful build 
* Serial Terminal
* Compile/Program buttons/keys
* Detecting PIC name from code and passing it as variable to Programmer executable
* Set file as Active JAL file and compile that irrespective of file you are editing


