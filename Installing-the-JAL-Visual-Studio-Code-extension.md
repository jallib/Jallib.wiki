# Introduction
There is a Visual Studio Code extension for JAL which includes JAL syntax highlighting which makes JAL programming easier. Visual Studio Code runs on different platforms like Windows and Linux.

# Downloading the VS Code JAL extension
You can download the VS Code JAL extension from the extension market place.

The steps are as follows:
* From View --> Extensions open the extensions bar which will appear bar on the left
* Type ‘jal’ in the search bar and you will find the JAL extension
* Install the extension
* Select Terminal --> Configure Tasks
* In the tasks.json file replace the example by the contents of the file ‘tasks.json’ by the following:

' {
    // See https://go.microsoft.com/fwlink/?LinkId=733558
    // for the documentation about the tasks.json format
    // prefilled tasks.json for compiling a JAL file
    "version": "2.0.0",
    "tasks": [
        {
            "label": "Compile JAL File",
            "type": "process",
            "command": "${config:jal.paths.exePath}",
            "args": [
                "${file}",
                "-s",
                "${config:jal.paths.LibPath}"
            ],
            "presentation": {
                "reveal": "always",
                "panel": "new"
            },
            "problemMatcher": [],
            "group": {
                "kind": "build",
                "isDefault": true
            }
        }
    ]
} '


# Configuring the JAL extension
Perform the following steps:
* On the installed plug-in click on the ‘manage’ (or configuration) wheel.
* Select Extension Settings
* Set the paths to the JAL documentation, the JAL compiler, the JAL libraries and programmer (if present)

# Activating the compiler
You can set the default build task to run the compiler under Terminal --> Configure Default Build Task

The compiler can be activated by: 
* Terminal --> Run Task … and selecting the task Compile JAL File
* Terminal--> Run Build Task 
* Ctrl-shift-B

**If you have more files open, always activate the compiler form the main program.**

The compiler output appears at the bottom of the screen in a terminal window. If a compiler error occurs you can jump to that error in the Editor by pressing ctrl-click
