# Overview

There are various components to the StepBro framework:
* TestFramework file
* Stepbro Station Properties configuration file
<todo>

## TestFramework

The TestFramework.sbs file contains various models for executing testlists, such as InfiniteTest, FormalTest, and DirectTest.

The InfiniteTest will run a testlist in a loop forever while it passes.
This is useful for long-term testing, to test that a program does not fail randomly once every 100 times or after a certain amount of time or similar.

The FormalTest will run a testlist and generate a test report and test summary during the execution of the testlist.
This is useful for when you want to create a test report for CI or for when you want to release software.

The DirectTest will run a testlist directly and will not generate anything.
This is useful for quick testing where a formal test report is not needed.

### Explanation of TestFramework.sbs

<todo>

## StepBro Station Properties

The StepBro Station Properties file, is a file that contains information that can be utilized by StepBro to create generic test scripts while interacting with specific devices.

The StepBro Station Properties file should be added as a System Variable, with the variable name: STEPBRO_STATION_PROPERTIES. The value of the variable should be the path to your file, including the file, for example: c:\Users\USERNAME\Documents\StepBro Station Properties.cfg.

### Example

```
devices:
{
    Device01:
    {
        devicetype: CommPort,
        aliases: [FirstDevice, MainDevice],
        portname: "COM4",
        baudrate: 9600
    },
    Device02:
    {
        devicetype: CommPort,
        aliases: [SecondDevice, SecondaryDevice],
        portname: "COM5",
        baudrate: 9600
    }
}
```


At the top-level we define "devices" to be a set of devices, where in the example we have two devices.

We have a Device01, which is of the devicetype CommPort (i.e. COM Port), has two aliases that can be used, as well as Device01, in a StepBro script file.
It uses the portname "COM4", and has a baudrate of 9600.

The portname is different for each device and is different on each computer, so it would need to be checked on a case by case basis. This is also why this file is useful, as we would otherwise have to manually change a part of the StepBro script file if we want to use the device that is connected to each computer.

Then we have a Device02 that contains the same information, with different aliases and a different portname.