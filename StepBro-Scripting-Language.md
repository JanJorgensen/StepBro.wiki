# Introduction

Consider reading the [cheat sheet](https://github.com/JanJorgensen/StepBro/blob/master/additional/StepBro%20Cheet%20Sheet.md) for a quick overview of the script file syntax.

This chapter will describe the anatomy of a StepBro scripting file.

# Usings

In StepBro, the using keyword can be used in different ways. Each usage is described in the following chapters.

## Using other script file.
The _using_ statement can be used to include another file in a script file.
It is possible to either:
* specify the name and location of the other script file, or
* specify the namespace of the other script file, making StepBro search for a file with the same name plus the script file extension (.sbs).

Examples:
```
using @"..\scripts\TestFramework.sbs";
using "algorithms.sbs";
using LibraryProcedures;
```

## Using .NET namespace

When using built-in or addon code modules, the namespace for the .NET types to use can be specified with a _using_. This is equivalent to a _using_ in C#.


## Using a .NET generic data type.

# Data Types



# Procedures

Procedures are the central elements of StepBro scripts. Like in other structured programming languages, procedures implements the actions to be done by the script, and they can call other procedures. Procedures optionally have parameters and an optional return value, making it possible to specify the input data and to return data out of a procedure.

The documentation for procedures can be found [here](https://github.com/JanJorgensen/StepBro/wiki/Procedures).

# Testlists

A _testlist_ is a named list of file elements. The _testlist_ is typically used to implement test suites in a formal test setup.

The syntax is:
```
testlist <name> : <base>
{
    * <element>(<arguments>)
    ...
}
```

The _base_ of the _testlist_ is optional.<br>
Each entry is a reference to a file element; a _procedure_ or another _testlist_. <br>
The _arguments_ on each entry are optional. <br>
The _testlist_ can contain any number of entries.

Example:
```
testlist AllTests : TestSuite
{
    * SmokeTests
    * TemperatureTest
    * MotorTest
    * BluetoothTest
}
```

# Privacy of file element access

File elements are by default public, and can therefor be used from other files and from other namespaces.

That can be changed by using:
* _private_ <br> This will make the element inaccessible from outside the file or namespace of that element.
* _protected_ <br> This will make the element inaccessible from other namespaces.

Example:
```
private procedure ResetAllData()
{
    data.Clear();
    data.Initialize();
}
```

A file element can also explicitly be specified as _public_, to make it evident that it actually is public.