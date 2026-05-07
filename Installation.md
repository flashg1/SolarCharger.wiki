## How to migrate from TeslaSolarCharger/evSolarCharger to SolarCharger?

1. Follow the procedure in the [README](https://github.com/flashg1/SolarCharger?tab=readme-ov-file#installation) to install and configure the custom integration.  Unlike Blueprints, there is no need to create helpers for the custom integration.  All the required entities are created automatically by the custom integration.

2. Turn off the TeslaSolarCharger/evSolarCharger Blueprint.


## SolarCharger initial configuration

<img width="618" height="896" alt="image" src="https://github.com/user-attachments/assets/9465c37e-e823-41d7-bf79-a5951dd1f5fe" />

<img width="573" height="787" alt="image" src="https://github.com/user-attachments/assets/944f5dd1-6f61-4b3b-aa71-e9e199059b28" />


### Net power sensor
Sensor that expresses negative value in Watts for power exported to grid, or positive value for power imported from grid. This sensor is the feedback loop for adjusting power consumption.

### Wait net power update
Seconds to wait for net power sensor update.  The default is 20 seconds.  The wait net power update interval must be greater than or equal to the net power sensor update interval.

### Current update period
This defines how often to update the charge current.  The default is every 60 seconds.  The charge current update period must be greater than or equal to the wait net power update interval.


## What configs are required after installation?

The following configs are required as a minimum after installation.

Global defaults

<img width="413" height="200" alt="image" src="https://github.com/user-attachments/assets/4ceae126-bc98-42a3-9d72-02fd713982e8" />

### Effective voltage
This defines the charger effective voltage.


Local device

<img width="408" height="381" alt="image" src="https://github.com/user-attachments/assets/329e185f-9ccf-4f9a-9e9e-31022c084d81" />

### Max current
This defines the charger maximum current.

