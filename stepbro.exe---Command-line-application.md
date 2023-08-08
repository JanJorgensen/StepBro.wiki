The stepbro.exe console application is used to execute scripts. 

# Typical use

When using stepbro.exe to execute a script, the following will happen:

* StepBro.Core is initialized
* External code modules are loaded
* Specified script file is loaded
* The script file is parsed
  * All dependency script files are loaded.
  * All script files are parsed to check for errors.
  * Runtime code and data is created.
* The specified file element is executed, maybe through a specified _model_.
* During or after the script execution, the execution log can optionally be output to the console.
* Result files are optionally created (test report and execution log) efter ended script execution.

# Command-line Options

| Option          | Description                                                                           | Additional Note                      |
| --------------- | ------------------------------------------------------------------------------------- | ------------------------------------ |
| -v, --verbose   | Prints StepBro setup information, execution log and execution results to the console. | Defaults to false                    |
| -t, --trace     | Prints execution log to the console.                                                  | Defaults to false                    |
| -w, --wait      | Awaits key press before terminating.                                                  | Defaults to false                    |
| --report_result | Dumps the execution result.                                                           | Defaults to false                    |
| --exitcode      | Application exit code option (Normal, ReturnValue, Verdict or SubVerdict).            | Defaults to Normal                   |
| --lf            | Format of the printed execution log. Specify the name of the log entry converter addon to use. (AzureLog, Console, or SimpleCleartext) | When used, the execution log will be printed, and the 'trace' option is not necessary |
| -d, --debug     | Sets StepBro to debugging mode.                                                       |                                      |
| -e, --execute   | File element (procedure or test suite) to execute.                                    |                                      |
| -m, --model     | Model procedure to handle the execution of the target element. A _model_ is a _partner_ procedure used to execute the element through, instead of directly executing the element directly (a _testlist_ can't be executed directly).             | Look at TestFramework.sbs for models |
| -a, --arguments | Arguments for the specified procedure to be called. If more than one argument, the arguments must be comma separated.  |                                      |
| --help          | Display this help screen.                                                             |                                      |
| --version       | Display version information.                                                          |                                      |
| file (pos. 0)   | Script file to load.                                                                  |                                      |