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