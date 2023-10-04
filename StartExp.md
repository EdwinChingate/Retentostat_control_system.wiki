# StartExp

This function prepares a new experiment for execution.

![](https://github.com/EdwinChingate/Chemostat_control_system/blob/main/Flowcharts/Images/StartExp.svg)

Creates a new folder and prepares the required files for a new experiment. This function helps to keep track of each experiment in its own folder and copies relevant files for the reactor operation, such as the control software, the stoping software, the experiment's parameters, and the data and log files. It also saves the starting time for each new experiment to the experiment parameters file.

## Input

* [ExperimentParameters](https://github.com/EdwinChingate/Chemostat_control_system/wiki/ExperimentParameters)
* [reactor](https://github.com/EdwinChingate/Chemostat_control_system/wiki/reactor)

## Output

* [ExperimentLocationFile](https://github.com/EdwinChingate/Chemostat_control_system/wiki/ExperimentLocationFile)
* [ExperimentParameters](https://github.com/EdwinChingate/Chemostat_control_system/wiki/ExperimentParameters)

## Internal variables

* [location](https://github.com/EdwinChingate/Chemostat_control_system/wiki/location)
* [ReactorName](https://github.com/EdwinChingate/Chemostat_control_system/wiki/ReactorName)
* [start0](https://github.com/EdwinChingate/Chemostat_control_system/wiki/start0)

## Functions

* [CopyToDataFolder](https://github.com/EdwinChingate/Chemostat_control_system/wiki/CopyToDataFolder)
* [CreateWorkingFiles](https://github.com/EdwinChingate/Chemostat_control_system/wiki/CreateWorkingFiles)
