# Introduction

Consider reading the [cheat sheet](https://github.com/JanJorgensen/StepBro/blob/master/additional/StepBro%20Cheet%20Sheet.md) for a quick overview of the syntax.

## Using

The "using" statement can be used to include other files in a script file.

```
using @"TestFramework.sbs";
```

The above example includes the TestFramework.sbs file in the current file.

## Testlist

A testlist is a list of test cases that are executed with a model (for example the model FormalTest or DirectTest).

```
testlist ExampleList
{
    * TestCase01
    * TestCase02
}
```

The above testlist can be executed with, for example, the CLI command `stepbro.exe STEPBRO_FILE_NAME --execute ExampleList --model DirectTest`.

The TestCases need to be implemented before it will parse, however if the TestCases are implemented, the above command executes the list.

## Testcase

A test case is a procedure that inherits TestCase from TestFramework.sbs.

```
procedure void TestCase01() : TestCase
{
    step "First step";
        log("First step executed!");
}
```

The above example shows a simple test case where a step called "First step" is executed, which logs the "First step executed!" string.