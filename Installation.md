## How to migrate from TeslaSolarCharger/evSolarCharger to SolarCharger?

1. Follow the procedure in the [README](https://github.com/flashg1/SolarCharger?tab=readme-ov-file#installation) to install and configure the custom integration.  Unlike Blueprints, there is no need to create helpers for the custom integration.  All the required entities are created automatically by the custom integration.

2. Turn off the TeslaSolarCharger/evSolarCharger Blueprint.


## What configs are required after installation?

The following configs are required as a minimum after installation.

Global defaults

<img width="405" height="253" alt="image" src="https://github.com/user-attachments/assets/51acc492-7a78-4afe-8f35-908601fa6ded" />

### Current update period
This defines how often to update the charge current.  The default is every 60 seconds.

### Effective voltage
This defines the charger effective voltage.


Local device

<img width="408" height="381" alt="image" src="https://github.com/user-attachments/assets/329e185f-9ccf-4f9a-9e9e-31022c084d81" />

### Max current
This defines the charger maximum current.

