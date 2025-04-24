This guide will briefly show you all the basics about the StepBro scripting language and tools.

# Introduction

StepBro is a scripting engine and is aimed at **automating system testing**. <br>
System testing can be many different things, and StepBro is specifically aimed at **embedded systems testing**. <br>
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

In the StepBro scripting language, the central element type is the [procedure](https://github.com/JanJorgensen/StepBro/wiki/Procedures). <br>
A script file is mainly a list of defined/implemented procedures. There are though more file element types than procedures.

There is no concept of a main procedure in StepBro.<br> 
When running a StepBro script, the user must explicitly specify which procedure to run.

The example above defines a single procedure named "Greeting".

## Namespace

Every script file has a logical namespace. As you saw in the example above, the namespace can be specified using the `namespace` keyword.<br>
If a script file does not have a namespace, the namespace will implicitly be the name of the script file, where any space characters are replaced with an underscore ('_').

All the file elements in a script file are associated with the namespace of the file.

## Using

In the top of a script file, the dependencies of the file are each referenced with the `using` keyword.<br>

A `using` references can be either:

* the namespace of another script file
* the name of another script file
* a .NET namespace (for referencing .NET types)

## File Elements

The main content of a script file is definitions of different _file elements_.<br>
There are different types of file elements, where the most important are:

* Procedure
* Testlist
* Variable
* Constants and config-values

The different file element types are described in separate sections below.

# Variables

Variables are defined much like in C#. An integer variable would be defined like this:

    int currentSpeed = 0;

Unlike in C#, it is perfectly file to define variables in _file scope_, and these variables will effectively be global variables. If a file scope variable shouldn't be a global variable, it must be make _private_, like this:

    private int currentSpeed = 0;

# Data Types

In StepBro scripts, there are both support for some basic data types and for any other .NET data type.

## Basic data types

In StepBro there are a few basic data types for variables and expressions.
These types are generally used exactly as in C#, but some values are specified in another way in StepBro.


| **Type**        | **Description**                                                     | **.NET type**                      |
| --------------- | ------------------------------------------------------------------- | ---------------------------------- |
| bool            | Boolean value that is either 'true' or 'false'.                     | System.Bool                        |
| int, integer    | 64-bit signed integer value.                                        | System.Int64 (**NOT** an Int32 !!) |
| decimal, double | Floating point decimal value.                                       | System.Double                      |
| string          | Text, as a sequence of UTF-16 characters.                           | System.String                      |
| filepath        | A string used to specify a file path, optionally using "shortcuts". | StepBro.Core.File.FilePath         |
| verdict         | Enumeration of test verdict values.                                 | StepBro.Core.Data.Verdict          |
| datetime        | Represents an instant in time, expressed as a date and time of day. | System.DateTime                    |
| timespan        | Represents a time interval.                                         | System.TimeSpan                    |

### The _filepath_ type

A _filepath_ variable can be thought of as a specially handled string.<br>
The value of a _filepath_ variable, constant or configuration value will be evaluated, and resolved into an absolute file path string. That means that specifying its value using a relative path or using a _shortcut_ will result in a resolved absolute path.<br>
More about this [here](https://github.com/JanJorgensen/StepBro/wiki/The-filepath-data-type).

### The _verdict_ type

The _verdict_ enum is used to indicate the basic result of a test operation. The underlying .NET type is _StepBro.Core.Data.Verdict_. <br>
The values of the enum all have (except one) a short script keyword.

| **Value**    | .NET                 | **Description**                                                |
| ------------ | -------------------- | -------------------------------------------------------------- |
| unset        | Verdict.Unset        | The operation has no verdict.                                  |
| pass         | Verdict.Pass         | All test expectations in operation were fulfilled.             |
| inconclusive | Verdict.Inconclusive | A pass/fail test result could not be determined.               |
| fail         | Verdict.Fail         | One or more expectations in operation were not fulfilled.      |
|              | Verdict.Abandoned    | Indicates that the user chose to abandon/break a running test. |
| error        | Verdict.Error        | A fatal or unexpected error occurred.                          |

## .NET data types

Besides the basic data types mentioned above, any public enum, struct or class defined in a .NET assembly can be used.<br>
The used .NET assemblies can be divided into three main categories:
* StepBro framework
* .NET system assemblies
* Plugin/addon assemblies for custom components

Often it is very easy to use a special data type, because either the type is only used through a object method or a property.<br>
In the example below, it it not necessary to state the data type returned by the 'Data' property.

```
int length = myObject.Data.Length;
```

### Using a .NET generic data type.

Generic .NET types can be used by creating an alias type with a _using_ statement. This is necessary because a generic type cannot be specified in other statements or expressions. <br>
In the example below, a type named 'StringList' is defined as an alias for a generic _List_ of strings (`List<string>`):

```
using StringList = System.Collections.Generics.List<string>;
```

### Type definition statement 

The `typedef` keyword can be used to define an alias or [type definition](https://github.com/JanJorgensen/StepBro/wiki/Type-definition-statement-%E2%80%90-the-typedef-keyword) for an existing data type.<br>
In the example below, a type named "InstrumentConnection" is defined to be a _SerialTestConnection_ type.

```
typedef InstrumentConnection = SerialTestConnection;
```

# SI Prefixes

Because StepBro is created to be used in real-world setups, using SI prefixes in specified numeric values make the scripts a bit more readable.
The supported prefixes are:

| P    | T    | G    | M    | K    | m     | u     | n    | p     |
| ---- | ---- | ---- | ---- | ---- | ----- | ----- | ---- | ----- |
| Peta | Tera | Giga | Mega | Kilo | milli | micro | nano | pico  |
| 1e15 | 1e12 | 1e9  | 1e6  | 1e3  | 1e-3  | 1e-6  | 1e-9 | 1e-12 |

Examples:
```
int k = 60K;         // 60000
int g = 1.21G;       // 1210000000
decimal b = 16.6m;   // 0.0166
```

# Timespan value format

A timespan value can either be specified in number of seconds, or in hours, minutes and seconds format.

Example: 

```
timespan t1 = 17.5ms;   // 17.5 milli seconds.
```

| Value        | Description                           |
| ------------ | ------------------------------------- |
| 100s         | 100 seconds                           |
| 14.4s        | 14.4 seconds                          |
| 22.8ns       | 22.8 nano seconds                     |
| @8:30        | 8 minutes and 30 seconds              |
| @0:03.218    | 3.218 seconds                         |
| @2:15:00     | 2 hours and 15 minutes                |
| @7:24:56.62  | 7 hours, 24 minutes and 56.62 seconds |

# Procedures

[Procedures](https://github.com/JanJorgensen/StepBro/wiki/Procedures) are the central elements of StepBro scripts.<br>
Like in other structured programming languages, procedures implements the actions to be done by the script, and they can call other procedures. 

Procedures can have any number of parameters, making it possible to pass input data when calling the procedure and to return data to the caller.<br>
A procedure can also have a return type, to specify a single return value from the called procedure.

The procedure "RegisterPerson" in the example below has two parameters, a string parameter named "name" and a boolean parameter named "paying", and it has a numeric integer (`int`) return value.

```
procedure int RegisterPerson(string name, bool paying)
{
    var person = personDatabase.Add(name, paying);
    return person.GuestNumber;
}
```

The keyword `procedure` is actually optional in a procedure definition.<br>

The keyword `void` is used as return type when a procedure has no return value. Like this:

```
procedure void DoSomething()
{
    log("Doing something serious about it...");
}
```

# Testlists

A `testlist` is a named list of file elements, where each element must be either a procedure or another testlist.<br>
A [testlist](https://github.com/JanJorgensen/StepBro/wiki/Testlist) is typically used to implement  a test suite in a formal test setup.

Example of a `testlist` definition:

```
testlist AllTests
{
    * SmokeTests
    * TemperatureTest
    * MotorTest(motor: 0, ramp: 75ms)
    * MotorTest(motor: 0, ramp: 500ms)
    * MotorTest(motor: 1, ramp: 75ms)
    * MotorTest(motor: 1, ramp: 500ms)
}
```

# Privacy of file element access

File elements are by default _public_, and can therefore be used from other files and from other namespaces.

That can be changed by using:
* _private_ <br> This will make the element inaccessible from outside the file or namespace of that element.
* _protected_ <br> This will make the element inaccessible from other namespaces.

Example:
```
private procedure void ResetAllData()
{
    data.Clear();
    data.Initialize();
}
```

A file element can also explicitly be specified as _public_, to make it evident that it actually is public.
 