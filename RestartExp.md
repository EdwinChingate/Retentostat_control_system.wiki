# RestartExp

This function prepares an experiment to continue execution after an interruption.

![](https://github.com/EdwinChingate/Chemostat_control_system/blob/main/Flowcharts/Images/RestartExp.svg)

Prepares the required files to continue an experiment, including the control software, the stoping software, and the experiment's parameters. This function is useful for updating files or when the experiment needs to be stopped for maintenance.

## Input

* [ExperimentParameters](https://github.com/EdwinChingate/Chemostat_control_system/wiki/ExperimentParameters)
* [reactor](https://github.com/EdwinChingate/Chemostat_control_system/wiki/reactor)

## Internal variables

* [location](https://github.com/EdwinChingate/Chemostat_control_system/wiki/location)
* [ReactorName](https://github.com/EdwinChingate/Chemostat_control_system/wiki/ReactorName)

## Functions

* [CopyToDataFolder](https://github.com/EdwinChingate/Chemostat_control_system/wiki/CopyToDataFolder)
