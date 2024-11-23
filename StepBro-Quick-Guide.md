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
| verdict         | Enumeration of test verdict values.                                 | StepBro.Core.Data.Verdict          |
| datetime        | Represents an instant in time, expressed as a date and time of day. | System.DateTime                    |
| timespan        | Represents a time interval.                                         | System.TimeSpan                    |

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

## Other data types

Any public enum, struct or class defined in the .NET Framework, in the StepBro.Core assembly or in any of the loaded code modules can be used.

Often it is very easy to use a special data type, because either the type is only used through a static method or a property on an object. <br>

In this example, it it not necessary to know the exact name of the object type returned by the 'Data' property.

```
int length = myObject.Data.Length;
```

Generic .NET types can be used by creating _using_ statements, as described in a previous section.

## SI Prefixes

Because StepBro is created to be used in real-world setups, interacting with the real world, the scripts will often have to specify 
The supported SI prefixes, used for numeric values, are:

| P    | T    | G    | M    | K    | m     | u     | n    | p     |
| ---- | ---- | ---- | ---- | ---- | ----- | ----- | ---- | ----- |
| Peta | Tera | Giga | Mega | Kilo | milli | micro | nano | pico  |
| 1e15 | 1e12 | 1e9  | 1e6  | 1e3  | 1e-3  | 1e-6  | 1e-9 | 1e-12 |

Examples:
```
int k = 60K;
int g = 1.21G;
decimal b = 16.6m;
```

## Timespan value format

When specifying a timespan value, there are two basic formats:
* in seconds
* in hours, minutes, seconds and fraction-of-a-second

When specifying a timespan in seconds, the 's' unit must be specified. The number of seconds can be specified in integer of decimal format, and an SI-prefix can be used.

Examples: 100s, 14.4s, 22.8ns
```
timespan t1 = 100s;
var t2 = 14.4s;
timespan t3 = 22.8ns;
```

When using hour-minute-second format, the value must be prefixed with the '@' character. <br>
The format is: @h:mm:ss.f <br>
where 'h' i hours, 'mm' is minutes, 'ss' is seconds and 'f' is the fraction-of-a-second. <br>
If hours are specified, the minutes and seconds must be two digits. <br>
If minutes are specified, the seconds must be two digits. <br>
If hours and minutes are not specified, seconds can any number of digits, but at least one.
The fraction-of-a-second is optional and can be any number of digits.

Examples: @8:30, @0:03.218, @2:15:00, @7:24:56.62

# Variables

Variables are just like variables in C/C++/C#. <br>
In StepBro variables can be defined either in file scope or in procedures.

## File Scope Variables

There is a special thing about file scope variables that are **class types**, when scripts are executed through an IDE, editor or custom application. <br> 
The variable objects are instantiated and initialized once when the script is parsed the very first time, and the object stays alive after the parsing. <br> 
After that, the script file(s) can be changed, parsed and executed any number of times while the variable object stays the same (!). During script execution, the objects can change state and their data can change, making it possible that objects have a completely different initial state between two executions. If a variable object must have a known state at the beginning of each execution, the script must explicitly ensure that. <br>
The idea behind this is the requirement that StepBro should behave right in a "workbench" like application, where executions (procedure or testlist) are started manually by the user, any number of times and in any sequence.

# Type Definition statement - _typedef_

When using the same type for different purposes, it is possible to create a specific type for each usage. That makes the StepBro parser able to check if a variable is used for a wrong purpose. <br>
In the following example, two different devices are using the same type of connection, the _SerialTestConnection_. The _typedef_ statements creates two different types, so procedures can use the right as parameter type, making the parser report an error if a variable of another type is passed to the procedure as argument.

```
typedef ProductConnection : SerialTestConnection;
typedef RelayControllerConnection : SerialTestConnection;

ProductConnection productConn = ProductConnection("COM3", 115200);
RelayControllerConnection relayConn = RelayControllerConnection("COM26", 9600);
```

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
    * MotorTest(motor: 0, ramp: 75ms)
    * MotorTest(motor: 0, ramp: 500ms)
    * MotorTest(motor: 1, ramp: 75ms)
    * MotorTest(motor: 1, ramp: 500ms)
    * BluetoothTest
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
 