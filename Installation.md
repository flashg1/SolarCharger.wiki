## How to migrate from TeslaSolarCharger/evSolarCharger to SolarCharger?
Hey, your favourite solar charger is now a full-fledged Home Assistant custom integration!  It is much easier to use without the need to create helper entities because the required control entities are automatically created by the integration.  It has finer control of charge behaviour, improved functionality and diagnostics, and a whole lot more ...  Please give it a try!

1. Follow the procedure in the [README](https://github.com/flashg1/SolarCharger?tab=readme-ov-file#installation) to install and configure the custom integration.  Unlike Blueprints, there is no need to create helpers for the custom integration.

2. Turn off the [TeslaSolarCharger](https://github.com/flashg1/TeslaSolarCharger)/[evSolarCharger](https://github.com/flashg1/evSolarCharger) Blueprint.


## SolarCharger initial configuration
<img width="497" height="616" alt="image" src="https://github.com/user-attachments/assets/95e64eb7-4c78-41a6-9434-956f6b77aa40" />

### Net power sensor
Sensor that expresses negative value in Watts for power exported to grid, or positive value for power imported from grid. This sensor is the feedback loop for adjusting power consumption.

### Charger current update period
The charger current update period defines how often to adjust the charge current, **and hence how often the charger API is polled**.  The default is every 60 seconds.  The charger current update period must be greater than or equal to the net power sensor update period.

The actual charger current update is triggered on a net power update cycle provided the charger current update period has elapsed, or just about to elapse.

If you are uncertain about the net power sensor update period, please check the [median net allocated power period](https://github.com/flashg1/SolarCharger/wiki/User-guide#median-net-allocated-power-period) in the diagnostic section.


## What configs are required after installation?
The following configs are required as a minimum after installation and adding charger,

- Effective voltage
- Max current

### Global defaults
<img width="413" height="200" alt="image" src="https://github.com/user-attachments/assets/4ceae126-bc98-42a3-9d72-02fd713982e8" />

#### Effective voltage
This defines the charger effective voltage.


### Local device
<img width="408" height="381" alt="image" src="https://github.com/user-attachments/assets/329e185f-9ccf-4f9a-9e9e-31022c084d81" />

#### Max current
This defines the charger maximum current. The maximum current is required to determine the maximum power that can be allocated to the device during power allocation and rebalancing.

#### Max charge speed
Please see [user guide](https://github.com/flashg1/SolarCharger/wiki/User-guide#max-charge-speed) for description.


## How to reconfigure net power and charger current update period?
Settings > Devices & services > SolarCharger > 3-dots next to cog wheel > Reconfigure

Please see [SolarCharger initial configuration](https://github.com/flashg1/SolarCharger/wiki/Installation#solarcharger-initial-configuration) for more information.


## How to delete and re-add the SolarCharger integration?
**IMPORTANT NOTE**

Please note down all your customised configs done via "SolarCharger > Settings (cog wheel)" before removing the integration so that you can manually put them back later if required.  Please see [SolarCharger config files](https://github.com/flashg1/SolarCharger/wiki/Installation#solarcharger-configuration-files) for more information.

### To delete the integration:
Settings > Devices and services > Integration tab > SolarCharger > 3-dots next to cog wheel > Delete

<img width="1041" height="717" alt="image" src="https://github.com/user-attachments/assets/d5c7292d-5c2a-4715-81df-e1a4423a557b" />

### To re-add the integration:
Settings > Devices and services > Integration tab > Add integration > Search for "SolarCharger"

Redo any config customisation that you need.


## SolarCharger configuration files
Starting with v0.10.0, SolarCharger custom configs in settings (cog wheel) are now saved in configuration files in /config/.storage directory.  The files start with the name "solarcharger" (see examples below). These files are only used when you recreate a SolarCharger device so that you don't have to enter the same configurations everything time you delete and re-add the integration.

The files can be removed if you need to recreate SolarCharger devices from scratch.

```
\\homeassistant.local\config\.storage

solarcharger.custom_hot_water
solarcharger.custom_vulcan_1500w_heater
solarcharger.device
solarcharger.global_defaults
solarcharger.source
solarcharger.tesla_custom_tesla23m3
```

## Keep current config and history when updating SolarCharger
The instructions here have not gone through thorough testing and might not work for all scenarios.

A SolarCharger entity ID is made up of following parts,
```
[HA Domain].[SolarCharger Prefix]_[Charger Domain]_[Device Name]_[Entity Key]
```
For example, the entity ID for "Net allocated power" is,
```
sensor.sc_tesla_custom_tesla23m3_net_allocated_power
```
where,
 - HA Domain = sensor
 - SolarCharger Prefix = sc
 - Charger Domain = tesla_custom
 - Device Name = tesla23m3
 - Entity Key = net_allocated_power

T
A successful migration from the old name to the new name keeping history is not dependent on the "SolarCharger Prefix", but is dependent on the other 4 parameters staying the same.  So it should be possible to keep history and config if we are only changing "SolarCharger Prefix".

In order to keep config and history for the SolarCharger entities, the migration steps must be carried out in the order specified.

### Step 1 - Update to latest version
Just update SolarCharger to the latest version, and then restart HA. Do **NOT** manually delete the old version then reinstall the new version at this stage.

### Step 2 - Check entities after update
After the update and restart, you should see some entities are unavailable because they have been renamed. The history for those renamed entities cannot be migrated, but the config and history for the other available entities can be migrated.

<img width="408" height="442" alt="image" src="https://github.com/user-attachments/assets/55f602e2-899b-440c-8923-574b9f1306ae" />

### Step 3 - Migrate the entities to the new name

Settings > Devices and services > Integration tab > SolarCharger > Select your device > Click the 3-dots > select "Recreate entity IDs".

<img width="415" height="535" alt="image" src="https://github.com/user-attachments/assets/a2c8b62b-e889-4c91-80e1-333dbb8de60e" />

Inspect the entity IDs to be renamed, noting that this will affect your existing automations and templates using the old name. Click "Update" if you are happy with this change.

<img width="405" height="649" alt="image" src="https://github.com/user-attachments/assets/4e7d400b-c999-495b-927b-1e71cd6a9997" />

**Repeat this step for all your SolarCharger devices, including the "Global defaults" device.**

### Step 4 - Migrate settings in SolarCharger config files
Once completed all steps above, follow this procedure [here](https://github.com/flashg1/SolarCharger/wiki/Installation#how-to-delete-and-re-add-the-solarcharger-integration) to delete and re-add the integration to update the SolarCharger config files. These config files are used to store the configs done via settings (cog wheel), ie.

Settings > Devices and services > Integration tab > SolarCharger > cog wheel


