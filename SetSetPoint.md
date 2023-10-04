# SetSetPoint

This function defines a reference weight for the control system to ensure accurate hydraulics, even when the reactor's weight is subject to disturbances and changes.

![](https://github.com/EdwinChingate/Chemostat_control_system/blob/main/Flowcharts/Images/SetSetPoint.svg)

The reactor is not fixed on the scale, so its weight is subject to disturbances and changes from one experiment to another and during sampling. The control system requires a reference weight, SetPoint, to operate according to the desired hydraulics.

This function defines the reference weight for the control system by evaluating changes in the reactor's weight while the reactor is stopped. The user can trigger this process when starting a new experiment, after maintenance, or after sampling.


## Input

* [ExperimentParameters](https://github.com/EdwinChingate/Chemostat_control_system/wiki/ExperimentParameters)
* [reactor](https://github.com/EdwinChingate/Chemostat_control_system/wiki/reactor)

## Output

* [ExperimentParameters](https://github.com/EdwinChingate/Chemostat_control_system/wiki/ExperimentParameters)

## Internal variables

* [move](https://github.com/EdwinChingate/Chemostat_control_system/wiki/move)
* [SetPoint](https://github.com/EdwinChingate/Chemostat_control_system/wiki/SetPoint)
* [start](https://github.com/EdwinChingate/Chemostat_control_system/wiki/start)

## Functions

* [ScaleRead](https://github.com/EdwinChingate/Chemostat_control_system/wiki/ScaleRead)
