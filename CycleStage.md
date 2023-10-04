# CycleStage

 This function controls the reactor by defining the tasks it should perform based on its current stage.

![](https://github.com/EdwinChingate/Chemostat_control_system/blob/main/Flowcharts/Images/CycleStage.svg)

Defines the reactor tasks to do based on the current stage of the experiment. A full cycle is made up of 6 stages: two for feeding, two for extracting, and two for resting and ensuring good mixing. The function also keeps track of the reactor's stage after every action.	

## Input

* [ExperimentParameters](https://github.com/EdwinChingate/Chemostat_control_system/wiki/ExperimentParameters)
* [reactor](https://github.com/EdwinChingate/Chemostat_control_system/wiki/reactor)
* [CycleVec](https://github.com/EdwinChingate/Chemostat_control_system/wiki/CycleVec)
* [stage](https://github.com/EdwinChingate/Chemostat_control_system/wiki/stage)

## Output

* [ExperimentParameters](https://github.com/EdwinChingate/Chemostat_control_system/wiki/ExperimentParameters)


## Internal variables

* [cycle](https://github.com/EdwinChingate/Chemostat_control_system/wiki/cycle)

## Functions

* [Effluent](https://github.com/EdwinChingate/Chemostat_control_system/wiki/Effluent)
* [Influent](https://github.com/EdwinChingate/Chemostat_control_system/wiki/Influent)
* [RestingStage](https://github.com/EdwinChingate/Chemostat_control_system/wiki/RestingStage)
* [StopReactor](https://github.com/EdwinChingate/Chemostat_control_system/wiki/StopReactor)
* [Waiting](https://github.com/EdwinChingate/Chemostat_control_system/wiki/Waiting)
