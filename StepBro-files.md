# StepBro file types

In StepBro the different files and file types are:

* Application files
* Configuration files
* Script files
* Output files

## Application files
These files are in general the binary files for the StepBro applications and assemblies. <br>
The files are installed on the host machine by the StepBro installer found in [GitHub StepBro Releases](https://github.com/JanJorgensen/StepBro/releases).

## Configuration files

There are several files used to configure StepBro. The different files and file types are:

* "StepBro Plugins.cfg"
* StepBro Station Properties
* "StepBro.cfg" files

### The "StepBro Plugins.cfg" file

This file is installed in the StepBro/bin/Modules folder, and it identifies the plugin .NET assemblies StepBro should use.

## Script files

The StepBro script files generally has the '.sbs' file extension.<br>

### Script files in the installation

The StepBro installation has a few script file for different purposes, like:

* Demonstration<br>
  Shows the different functionalities, to give some inspiration and an ide of the possibilities.
* Example<br>
  Files that shows how different script tasks can be done.
* Template<br>
  Files that can be copied to the users script files, to be used directly or to be modified to the users preferences or needs.
* Self test<br>
  Test scripts that can be used to check whether the StepBro installation works as expected.

### User created script files

TODO

## Output files

The two basic output file types in StepBro are:

* Execution log files
* Execution report files

Files of both types can be created during or at the end of a script execution. <br>
StepBro has some build-in formatters/generators for some different output file formats.
The console application, stepbro.exe, has command line parameters for activation of the output files creation and for selecting the format, location and name of the output files.
