This guide will briefly show you all the basics about the StepBro scripting language and tools.

# Introduction

StepBro is a scripting engine and is aimed at **automating system testing**. <br/>
System testing can be many different things, and StepBro is specifically aimed at **embedded systems testing**. <br/>
But StepBro is also very well suited for laboratory test automation in electronics hardware development and also for desktop application automation.

The scripting language is very much inspired from C#, and as you will see, a big part of the language is similar to C#. 

# Script file structure

StepBro is case-sensitive, like C++ and C#. As in C#, the declaration and implementation is joined in files with the extension _sbs_.

This is an example of a simple StepBro script file.

    using System;

    namespace Demo;

    procedure void Greeting()
    {
        log("Hello World!");
    }

In the StepBro scripting language, the central element type is the procedure definition. <br/>
A script file is mainly a list of defined/implemented procedures. There are though more file element types than procedures.

There is no concept of a main procedure in StepBro.<br/> 
When running a StepBro script, the user must explicitly specify which procedure to run.

The example above defines a single procedure named "Greeting".

## Namespace

Every script file has a logical namespace. As you saw in the example above, the namespace can be specified using the `namespace` keyword.<br/>
If a script file does not have a namespace, the namespace will implicitly be the name of the script file, where any space characters are replaced with an underscore ('_').

All the file elements in a script file are associated with the namespace of the file.

## Using

In the top of a script file, the dependencies of the file are each referenced with the `using` keyword.<br/>

A `using` references can be either:

* the namespace of another script file
* the name of another script file
* a .NET namespace (for referencing .NET types)

# Variables

Variables are defined much like in C#. An integer variable would be defined like this:

    int currentSpeed = 0;

Unlike in C#, it is perfectly file to define variables in _file scope_, and these variables will effectively be global variables. If a file scope variable shouldn't be a global variable, it must be make _private_, like this:

    private int currentSpeed = 0;


 