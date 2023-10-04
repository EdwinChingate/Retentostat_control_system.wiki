# Delay

Stops the reactor's operation based on the user's input and compensates for it with resting stages.

![](https://github.com/EdwinChingate/Chemostat_control_system/blob/main/Flowcharts/Images/Delay.svg)

This function stops the reactor's operation based on the user's input. To ensure that the reactor is in a safe state before stopping, the function compensates for the interrupted stage with resting stages.

## Input

* [ExperimentParameters](https://github.com/EdwinChingate/Chemostat_control_system/wiki/ExperimentParameters)
* [reactor](https://github.com/EdwinChingate/Chemostat_control_system/wiki/reactor)

## Output

* [ExperimentParameters](https://github.com/EdwinChingate/Chemostat_control_system/wiki/ExperimentParameters)

## Internal variables

* [stage](https://github.com/EdwinChingate/Chemostat_control_system/wiki/stage)
* [wait](https://github.com/EdwinChingate/Chemostat_control_system/wiki/wait)

## Functions

* [Waiting](https://github.com/EdwinChingate/Chemostat_control_system/wiki/Waiting)
