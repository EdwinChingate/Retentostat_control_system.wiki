# **Connect**

Connects to the Trinamic microcontroller responsible for the desired pump.

![Connect](https://github.com/EdwinChingate/Chemostat_control_system/blob/main/Flowcharts/Images/Connect.svg)

This function uses the ConnectionManager module from the PyTrinamic library to connect to the Trinamic microcontroller responsible for the desired pump. It uses a try-except while loop to avoid failures related to the USB connection. If an error occurs, the function reports it and retries the connection process.

## Input

* [port](https://github.com/EdwinChingate/Chemostat_control_system/wiki/port)
* [reactor](https://github.com/EdwinChingate/Chemostat_control_system/wiki/reactor)
* [ExperimentsParameters](https://github.com/EdwinChingate/Chemostat_control_system/wiki/ExperimentParameters)

## Output

* [BoardConnector](https://github.com/EdwinChingate/Chemostat_control_system/wiki/BoardConnector)


## Functions

* [WriteError](https://github.com/EdwinChingate/Chemostat_control_system/wiki/WriteError)
