# CheckToAdjust

Charges microbial culture media or extracts sample from the reactor, depending on the user's selection in the ExperimentParameters spreadsheet.

![CheckToAdjust](https://github.com/EdwinChingate/Chemostat_control_system/blob/main/Flowcharts/Images/CheckToAdjust.svg)


This function is used when starting a new experiment, extracting a desired amount of sample, or after sampling from the reactor. The user specifies the amount of microbial culture media to charge (in grams) or the amount of sample to extract in the ExperimentParameters spreadsheet.

## Input

* [reactor](https://github.com/EdwinChingate/Chemostat_control_system/wiki/reactor)
* [ExperimentsParameters](https://github.com/EdwinChingate/Chemostat_control_system/wiki/ExperimentParameters)

## Output

* [ExperimentsParameters](https://github.com/EdwinChingate/Chemostat_control_system/wiki/ExperimentParameters)

## Internal variables

* [ChargeMass](https://github.com/EdwinChingate/Chemostat_control_system/wiki/ChargeMass)

## Functions

* [AdjustWeight](https://github.com/EdwinChingate/Chemostat_control_system/wiki/AdjustWeight)
* [StopReactor](https://github.com/EdwinChingate/Chemostat_control_system/wiki/StopReactor)
