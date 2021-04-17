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
