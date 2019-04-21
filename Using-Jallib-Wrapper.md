# Using "jallib" wrapper to work with the repository

This page describes how to install, configure and use the "jallib" wrapper script.

# What is the "jallib" wrapper script ?

"jallib" script can handle common tasks when working with the GitHub repository. Tasks include compiling, validating, indent code, generating doc, etc... Whether you're a user or a developper, you may want to have a look at it !


# Installing "jallib"

The script itself is a python script. It uses several dependencies. 

First, install python 3.5 from https://www.python.org/downloads/

# Configuring "jallib"

"jallib" wrapper is highly configurable but you can configure it to use default values. To do this, you can copy/paste one of the following shell script:

 - `tools\jallib.bat` for windows users
 - `tools/jallib.sh` for *nix users

The idea of these script is to configure it according to your installation, ideally put it in your PATH, and that's it, you're ready to use it !

These scripts can handle both the binary or the I-have-installed-all-dependencies way, you just have to comment/uncomment the corresponding chunk of code. Of course, you can modify and put other things in the shell scripts, if it can help you in your everyday jallib tasks :)


# Using "jallib"

## Compiling

`jallib help compile` will give you details about compiling files with jallib. Basically, once the script is configured, you just have to:

```
jallib compile file.jal
```

Note: jallib wrapper honors error code status, so if jalv2 compiler returns a code status 1, then the wrapper will do the same.

## Validating

`jallib help validate` will give you details about validating files, and checking how compliant they are according to the JallibStyleGuide. Basically:

```
jallib validate file.jal [...](file2.jal)
```

You can validate multiple files at a time. If all are compliant, it return 0, else if at least has failed, it returns a non-zero code status.

## reindent

`jallib help reindent` for more... This action takes a file as input, re-indents it, and write the result back to the file. This is a convenient way to fulfill on JSG requirement about code layout. By default, and this is the jallib's standard, indentation is 3 spaces.

```
jallib reindent file.jal
```
