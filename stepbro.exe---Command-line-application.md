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
| -m, --model     | Model procedure to handle the execution of the target element.                        | Look at TestFramework.sbs for models |
| -a, --arguments |                                                                                       |                                      |
| --help          | Display this help screen.                                                             |                                      |
| --version       | Display version information.                                                          |                                      |
| file (pos. 0)   | Script file to load.                                                                  |                                      |