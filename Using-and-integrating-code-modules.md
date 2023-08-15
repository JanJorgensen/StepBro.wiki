# Introduction

Because StepBro is a general test automation system, it is important to be able to interface to any kind of device or instrument.

In general, StepBro can use any .NET7 compatible assembly as extension. <br>
The current way StepBro is selecting which assembly files to load is to read the file list from the "bin\Modules\StepBro Plugins.cfg" file in the StepBro installation folder. This will be changed/improved some day when needed.

# Integrating StepBro into custom code modules

While StepBro, as mentioned, can use any .NET7 compatible assembly, modules created for use with StepBro can make use of some of the StepBro features, types and interfaces, to make the user experience better.

## Adding dependency to StepBro in a Visual Studio project.

**TODO**

## StepBro features to use

### The _Public_ attribute

The _StepBro.Core.Api.PublicAttribute_ can be used to specifically select which types to make visible for StepBro scripts. <br>
If the attribute is not used at all in a module, StepBro will use the normal _IsPublic_ property to determine whether a type should be visible from StepBro.

Example:
```
[Public]
public class InstrumentController
{
  ...
}
```

### The _Implicit_ attribute

The _StepBro.Core.Api.ImplicitAttribute_ can be used to make StepBro automatically set a method parameter to some expected value / reference when called from a script.

Example:
`bool SendStuff( [Implicit] ISomeInterface interface, string message ) { ... }`

### Using the common log

The StepBro.Core.Logging.ILogger interface can be used by objects to use the general execution log. 

### Using the context interface

**TODO**

The StepBro.Core.Execution.ICallContext 

### The ISettableFromPropertyBlock interface

The _StepBro.Core.Data.ISettableFromPropertyBlock_ interface can be used on a class, to enable the StepBro parser to set any custom data for a value object in a script variable.

In this example, the InstrumentController class uses this interface.
```
public class InstrumentController : StepBro.Core.Data.ISettableFromPropertyBlock
{
    public void Setup(StepBro.Core.Logging.ILogger logger, StepBro.Core.Data.PropertyBlock data)
    {
        ....
    }
    public TimeSpan Timeout { get; set; }
}
```

In a script, the above example class can be set like this:

```
InstrumentController myController = InstrumentController()
{
   Timeout: 10s,                              // This matches with the Timeout property on the object.
   TheExtraData:  { m1: true, m2: Jepper }    // This data will be passed to the Setup method.
}
```

All the data fields that does not match a property on the class, will be passed to the _ISettableFromPropertyBlock.Setup_ method.

The Setup method should scan the handed data, and use the _LogError_ method of the passed _logger_ parameter, to report it, if there are any fields in the data, that does not match the expected/compatible format, type or range.
