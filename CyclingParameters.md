# CyclingParameters

Processes the input hydraulic variables defined by the user for the experiment and uses them to define the control cycle. This is necessary because all operations are based on the reactor's weight, and lower and higher weights must be defined to operate this quasi-continuous system.

![](https://github.com/EdwinChingate/Chemostat_control_system/blob/main/Flowcharts/Images/CyclingParameters.svg)

## Input

* [ExperimentParameters](https://github.com/EdwinChingate/Chemostat_control_system/wiki/ExperimentParameters)
* [reactor](https://github.com/EdwinChingate/Chemostat_control_system/wiki/reactor)

## Output

* [CycleVec](https://github.com/EdwinChingate/Chemostat_control_system/wiki/CycleVec)

## Internal variables

* [Cycle](https://github.com/EdwinChingate/Chemostat_control_system/wiki/Cycle)
* [Diution](https://github.com/EdwinChingate/Chemostat_control_system/wiki/Dilution)
* [BulkMass](https://github.com/EdwinChingate/Chemostat_control_system/wiki/BulkMass)
* [SetPoint](https://github.com/EdwinChingate/Chemostat_control_system/wiki/SetPoint)
* [flow](https://github.com/EdwinChingate/Chemostat_control_system/wiki/flow)
* [inout](https://github.com/EdwinChingate/Chemostat_control_system/wiki/inout)
* [dw](https://github.com/EdwinChingate/Chemostat_control_system/wiki/dw)
* [hW](https://github.com/EdwinChingate/Chemostat_control_system/wiki/hW)
* [lW](https://github.com/EdwinChingate/Chemostat_control_system/wiki/lW)
* [Tpause](https://github.com/EdwinChingate/Chemostat_control_system/wiki/Tpause)
* [spectime](https://github.com/EdwinChingate/Chemostat_control_system/wiki/spectime)
