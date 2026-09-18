# GUI display examples

## Power flow card

https://github.com/flixlix/power-flow-card-plus

<img width="340" height="323" alt="image" src="https://github.com/user-attachments/assets/2e2cff90-843d-4693-a3e3-eba896edcc55" />

```
type: custom:power-flow-card-plus
entities:
  battery:
    entity: ''
    display_zero: false
  grid:
    entity: sensor.envoy_[ID]_current_net_power_consumption
  solar:
    entity: sensor.envoy_[ID]_current_power_production
    display_zero_state: true
  individual:
    - entity: sensor.solarcharger_tesla_custom_tesla23m3_consumed_power
      name: Tesla23m3
      icon: mdi:car
      display_zero: true
      secondary_info:
        entity: sensor.battery
        unit_of_measurement: '%'
    - entity: sensor.hot_water_power
      name: Hot water
      icon: mdi:water-boiler
      display_zero: true
      secondary_info:
        entity: sensor.shellyproem50_[ID]_em0_power
        display_zero: true
    - entity: sensor.vulcan_1500w_heater_plug_power
      name: Vulcan heater
      icon: mdi:heating-coil
      display_zero: false
      secondary_info:
        entity: sensor.solarcharger_custom_vulcan_1500w_heater_consumed_power
        display_zero: false
  home:
    secondary_info:
      entity: number.charge_limit
      unit_of_measurement: '%'
      display_zero: true
clickable_entities: true
display_zero_lines: true
use_new_flow_rate_model: true
base_decimals: 0
kilo_decimals: 1
min_flow_rate: 0.75
max_flow_rate: 6
max_expected_power: 2000
min_expected_power: 0.01
kilo_threshold: 10000
mega_threshold: 1000000
transparency_zero_lines: 0
sort_individual_devices: false
```

## SolarCharger Global defaults

<img width="384" height="617" alt="image" src="https://github.com/user-attachments/assets/b59b4e75-f8ac-4e2d-9819-1c95f8199462" />

Select the "Global defaults" device with width of 1 to display this card. More info [here](https://github.com/flashg1/SolarCharger/wiki/User-interface#solarcharger-cards) on how to add the card.

### Power monitor duration
Power allocations captured during the power monitor duration is used to calculate the median net allocated power value, which is used to determine whether or not to pause charging when available current is below minimum workable current, or resume charging when available current is 10% above minimum workable current. Charger is switched off when in paused state.  The default power monitor duration is 10 minutes.  Set 0 minutes to disable this function.

This function requires "Min workable current" to be set to a value other than zero, and a large sample size for reliable pausing/unpausing of charger.
```
Net allocated power sample size = Round (Power monitor duration / net power update period)
```

This function is automatically disabled when any of the following conditions are true.
- "Fast charge mode" is on.
- "Calibrate max charge speed" is on.
- "Min current" is equal to "Max current".
- Charge schedule has charge end time set, and needs to charge at max current to achieve the required SOC at charge end time.

Note that power monitor duration is only read once at the start of a charge session.  If setting value during a charge session, stop and restart charge for the new value to take effect.


## SolarCharger Controls & Sensors card

<img width="382" height="372" alt="image" src="https://github.com/user-attachments/assets/a82547b5-5879-47b6-8a0f-73191ddafefa" />

Please see [here](https://github.com/flashg1/SolarCharger/wiki/User-interface#solarcharger-cards) on how to add the card.

### Charge
Switch on to start charging, or switch off to stop charging.

### Run states
Possible run states are: Start, Initialise, Charge (sub-state: Self-depower), Pause, Tidy-up, End

#### Start
Set up starting variables for the charger.

#### Initialise
Wake up device to be charged.

#### Charge
Turn on charger and start charging.

#### Self-depower
The "Self-depower" state is a sub-state of the "Charge" state.  It is used to indicate the device reduced power consumption or turned off by itself while charging, eg. water heater turned off by a thermostat. Please see [Self-depower today](https://github.com/flashg1/SolarCharger/wiki/User-guide#self-depower-today) counter for more information.

#### Pause
Turn off charger and wait until the median net allocated power is equal to or above the minimum workable power resume threshold before resuming charge.

#### Tidy-up
Turn off charger.

#### End
The end state.


### Fast charge mode
Charge at max current.  Default is to charge using surplus solar electricity.

### Next charge time
This is used internally by SolarCharger to set the next charge session start time to achieve just-in-time SOC set by the charge limit and end time. It is used in conjunction with "Schedule charge" to schedule time for next charge session. See [weekly charge schedule](https://github.com/flashg1/SolarCharger/wiki/User-guide#charge-limit-7-days-schedule).

### Priority
Highest charge priority = 5  
Lowest charge priority = 100  
Default = 8  
Priorities reserved for system use = 0 to 4

Priority defines the order in which power is allocated to the devices, and can be any integer between 5 and 100.  Power is allocated to devices in the order of highest priority to lowest priority.  Deallocation to free up power occurs in reverse order, ie. from lowest priority to highest priority.  Devices with the same priority will be allocated power according to their power allocation weight.

### Power allocation weight
Used to calculate allocated power.  Power allocation weight is used when there are more than one charger and need to allocate power to each charger according to the weight.  Value must be 1 or greater in order for device to participate in power allocation.  Set value to 0 to disable allocation for device.  See [delta allocated power](https://github.com/flashg1/SolarCharger/wiki/User-guide#delta-allocated-power) for formula.

### Delta allocated power
Portion of net power allocated to charger at moment in time.
```
Delta allocated power = Net power * (Allocation weight / Total weight)
```

### Net allocated power
The charger's cumulative sum of delta allocated power.

### Consumed power
Power consumed by charger.

### Consumed energy today
Shows the estimated energy used to charge the device today. Value is in kWh, and is reset to zero at midnight.

### Create your own control card

<img width="444" height="570" alt="image" src="https://github.com/user-attachments/assets/d5d3d90f-f9d5-416e-a338-ab293ece9b45" />

```
type: entities
entities:
  - entity: switch.solarcharger_tesla_custom_tesla23m3_charge
    name: Charge
  - entity: sensor.solarcharger_tesla_custom_tesla23m3_run_state
    name: Run state
  - entity: switch.solarcharger_tesla_custom_tesla23m3_fast_charge_mode
    name: Fast charge mode
  - entity: datetime.solarcharger_tesla_custom_tesla23m3_next_charge_time
    name: Next charge time
  - entity: number.solarcharger_tesla_custom_tesla23m3_charger_priority
    name: Priority
  - entity: number.solarcharger_tesla_custom_tesla23m3_charger_power_allocation_weight
    name: Power allocation weight
  - entity: sensor.solarcharger_tesla_custom_tesla23m3_delta_allocated_power
    name: Delta allocated power
  - entity: sensor.solarcharger_tesla_custom_tesla23m3_net_allocated_power
    name: Net allocated power
  - entity: sensor.solarcharger_tesla_custom_tesla23m3_consumed_power
    name: Consumed power
  - entity: sensor.solarcharger_tesla_custom_tesla23m3_consumed_energy_today
    name: Consumed energy today
title: Tesla23m3 control
show_header_toggle: false
```


## SolarCharger Configuration card

<img width="386" height="500" alt="image" src="https://github.com/user-attachments/assets/8b9913ce-a20b-40f3-9361-8999e7b2cedb" />

Please see [here](https://github.com/flashg1/SolarCharger/wiki/User-interface#solarcharger-cards) on how to add the card.

### Max current
Set the charger maximum current.  The maximum current is required to determine the maximum power that can be allocated to the device during power allocation and rebalancing.

### Min current
Set the charger minimum current. The charge current will not fall below this value. Entity can be overridden in Settings (cog wheel), please see [example](https://github.com/flashg1/SolarCharger/wiki/Configuration#to-charge-at-maximum-current-between-specific-times).

### Step current list
Step current list is required for chargers that do not support 1A incremental steps.  Instead, the charger can only adjust current in predefined steps, eg. [0, 6, 10, 15, 30], in which case please ensure "Max current", "Min current" and "Min workable current" are valid steps in the list.  Default blank list (ie. []) is used to indicate 1A incremental steps.

### Min workable current
Specify charger minimum workable current in Ampere. If available current falls below the charger minimum workable current, the charge current will be set to 0A. OCPP charger may require the minimum workable current to be set to 6A.

### Min workable power pause threshold
Minimum workable power is calculated from minimum workable current (ie. power = voltage * current). A configurable buffer as a percentage of minimum workable power to raise or lower the threshold for entering pause state. This prevents rapid toggling between charging and paused states in borderline scenarios. The default is 0% of minimum workable power, ie. the charger will enter pause state if available power drops below the minimum workable power. The percentage threshold can be positive or negative.

### Min workable power resume threshold
Minimum workable power is calculated from minimum workable current (ie. power = voltage * current). A configurable buffer as a percentage of minimum workable power to raise or lower the threshold for exiting pause state and resume charging. This prevents rapid toggling between charging and paused states in borderline scenarios. The default is +10% of minimum workable power, ie. the available power needs to be 10% above the minimum workable power before charger can exit pause state and resume charging. The percentage threshold can be positive or negative.

### Power factor
Set power factor to be used in real power calculation for reactive and non-linear loads. Default is 1 for resistive load.

### Poll charger update
Enable this if third-party charger integration requires polling for updates and does not provide a polling button.  Please turn this on if you are using Tesla Fleet, Tessie or Telemetry.

### Start state
Select the state to use when starting session. Possible states are Auto (default), Charge and Pause.

#### Auto
Automatically start with "Charge" state during daylight hours or "Pause" state during night time.

#### Charge
Always start with "Charge" state when starting session.

#### Pause
Always start with "Pause" state when starting session. Enable this to start device in pause state to facilitate monitoring of available solar for resistive load that uses a lot of energy when switched on, eg. hot water.

### Max charge speed
This is used to calculate the time required to charge the device for just-in-time charge scheduling.

### Calibrate max charge speed
Charges at max current until there is a 4% increase in current state of charge (SOC).  The collected data will be used to set the max charge speed (%/hour).  Note that SOC sensor entity must be defined and its starting value must be less than 92% in order for this function to work.

### Create your own charge config card

Settings > Devices & services > SolarCharger > Your charger > Configuration section

<img width="391" height="912" alt="image" src="https://github.com/user-attachments/assets/7a68772b-7c91-4f3e-a591-1fa42a73a664" />

```
type: entities
entities:
  - entity: number.solarcharger_tesla_custom_tesla23m3_charger_max_current
    name: Max current
  - entity: number.solarcharger_tesla_custom_tesla23m3_charger_min_current
    name: Min current
  - entity: number.solarcharger_tesla_custom_tesla23m3_charger_min_workable_current
    name: Min workable current
  - entity: >-
      number.solarcharger_tesla_custom_tesla23m3_charger_min_workable_power_pause_threshold
    name: Min workable power pause threshold
  - entity: >-
      number.solarcharger_tesla_custom_tesla23m3_charger_min_workable_power_resume_threshold
    name: Min workable power resume threshold
  - entity: number.solarcharger_global_defaults_power_monitor_duration
    name: Power monitor duration
  - entity: select.solarcharger_tesla_custom_tesla23m3_device_presence_sensor
    name: Device presence sensor
  - entity: switch.solarcharger_tesla_custom_tesla23m3_device_presence_trigger
    name: Device presence trigger
  - entity: switch.solarcharger_tesla_custom_tesla23m3_plugin_trigger
    name: Plugin trigger
  - entity: switch.solarcharger_tesla_custom_tesla23m3_sun_trigger
    name: Sun trigger
  - entity: switch.solarcharger_tesla_custom_tesla23m3_schedule_charge
    name: Schedule charge
  - entity: switch.solarcharger_global_defaults_reduce_charge_limit_difference
    name: Reduce charge limit difference
  - entity: switch.solarcharger_tesla_custom_tesla23m3_poll_charger_update
    name: Poll charger update
  - entity: select.solarcharger_tesla_custom_tesla23m3_start_state
    name: Start state
  - entity: number.solarcharger_tesla_custom_tesla23m3_charger_max_speed
    name: Max charge speed
  - entity: switch.solarcharger_tesla_custom_tesla23m3_calibrate_max_charge_speed
    name: Calibrate max charge speed
  - entity: select.solarcharger_tesla_custom_tesla23m3_exit_condition_sensor
    name: Exit condition sensor
  - entity: switch.solarcharger_tesla_custom_tesla23m3_exit_condition_trigger
    name: Exit condition trigger
title: Tesla23m3 config
show_header_toggle: false
```


## OCPP specific config

### Charge profile ID (default=1)
Set the profile ID used to set the charge current.  Default is 1.  If the charger fails to set the charge current, you might consider using a different charge profile ID or changing the stack level.  You might also consider clearing all existing charge profiles in the charger provided it is possible for you to recreate those profiles in case you need them again.

### Charge profile stack level (default=0)
Set the stack level (priority) of the charge profile in case it is required to work with existing charge profiles.  Set to -1 to use the maximum stack level (highest priority).


## SolarCharger Schedule card

<img width="382" height="750" alt="image" src="https://github.com/user-attachments/assets/1e065c84-6fef-4d43-8481-f9f5d24ce89e" />

Press the "Reset charge limit and time" button to reset to default values when required.  

Please see [here](https://github.com/flashg1/SolarCharger/wiki/User-guide#default-charge-limits) on how to set the default charge limit values.

## Charge limit 7 days schedule
The charge limit and end time combination define the time the car needs to be ready with the specified SOC. To use this function, please enable "Schedule charge".  Note that SOC sensor is required to estimate the charge start time if charge end time is set.

If charge end time is set to a value other than midnight, SolarCharger will try to achieve SOC set by the charge limit using surplus solar first unless there is not enough time, in which case it will charge at maximum current to reach charge limit. Max charge speed must have been [calibrated](https://github.com/flashg1/SolarCharger/wiki/User-guide#calibrate-max-charge-speed) in order for this to work.

Set charge end time to midnight (ie. 12:00:00 AM) to disable scheduling for the day, in which case SolarCharger will aim for the charge limit using surplus solar only and without guarantee of reaching charge limit.

Note that your HA login profile has configuration for time format, ie. either 24 or 12 hour time format.

### Schedule charge
Enable or disable the use of weekly schedule and charge limit settings.  This is used in conjunction with "Plug-in trigger" and "Sun trigger" to set charge limit and schedule charge according to weekly schedule.  If disabled, the charger will use existing charge limit already set for the device, and charges from solar only unless "Fast charger mode" is set.  See [weekly charge schedule](https://github.com/flashg1/SolarCharger/wiki/User-guide#charge-limit-7-days-schedule).

### Sun trigger
Enable or disable the use of sunrise start elevation to trigger start of charge session, and sunset end elevation trigger to stop the session. If disabled, SolarCharger will run irrespective of time of day once started until charge limit is reached. The start and end elevations are defined in global defaults.

### Plugin trigger
Enable or disable the act of plugging in the charger to trigger start of charge session.

### Device presence sensor
Select the ping ICMP entity for detecting presence of device.  Please see [setup instructions](https://github.com/flashg1/SolarCharger/wiki/User-guide#use-ping-to-detect-car-and-update-ha-to-get-latest-status) and [this](https://github.com/flashg1/SolarCharger/issues/19) for other possible entities that can be used.

### Device presence trigger
Enable or disable the use of ping ICMP entity to detect presence of device and update HA with latest data.  Device presence sensor must have been defined before enabling this trigger.

### Exit condition sensor
Binary sensor helper used by "Exit condition trigger" switch to end charging session if binary sensor template evaluates to true. For example, end session if "Consumed energy today" >= 9kWh, or "Self-depower today" >= 1.

### Exit condition trigger
If toggled on, charging session will end if "Exit condition sensor" evaluates to true. See [example](https://github.com/flashg1/SolarCharger/wiki/Configuration#how-to-end-charge-session-using-exit-condition-trigger-switch).

### Reduce charge limit difference
Look ahead to reduce charge limit difference between days.  Automatically charge more today if next 3 days have much higher charge limit and today has no charge end time, or if today has charge end time and SOC is just 1% below the required charge limit. See [Daily car charge limit settings](https://github.com/flashg1/SolarCharger/wiki/Configuration#daily-car-charge-limit-settings).

### Create your own charge schedule card

<img width="494" height="609" alt="image" src="https://github.com/user-attachments/assets/80d56104-1946-4b95-b639-83ffea8ae0cf" />

In order to display the card properly, removed left margins for icon and name in order to fit time into 2-column Grid card, ie. 

```
square: false
type: grid
cards:
  - type: entities
    entities:
      - entity: number.solarcharger_global_defaults_charge_limit_monday
        name: Monday
        card_mod:
          style:
            hui-generic-entity-row:
              $: |
                state-badge {
                  display: none;
                }
                .info {
                  margin-left:0 !important;
                }      
      - entity: number.solarcharger_global_defaults_charge_limit_tuesday
        name: Tuesday
        card_mod:
          style:
            hui-generic-entity-row:
              $: |
                state-badge {
                  display: none;
                }
                .info {
                  margin-left:0 !important;
                }      
      - entity: number.solarcharger_global_defaults_charge_limit_wednesday
        name: Wednesday
        card_mod:
          style:
            hui-generic-entity-row:
              $: |
                state-badge {
                  display: none;
                }
                .info {
                  margin-left:0 !important;
                }      
      - entity: number.solarcharger_global_defaults_charge_limit_thursday
        name: Thursday
        card_mod:
          style:
            hui-generic-entity-row:
              $: |
                state-badge {
                  display: none;
                }
                .info {
                  margin-left:0 !important;
                }      
      - entity: number.solarcharger_global_defaults_charge_limit_friday
        name: Friday
        card_mod:
          style:
            hui-generic-entity-row:
              $: |
                state-badge {
                  display: none;
                }
                .info {
                  margin-left:0 !important;
                }      
      - entity: number.solarcharger_global_defaults_charge_limit_saturday
        name: Saturday
        card_mod:
          style:
            hui-generic-entity-row:
              $: |
                state-badge {
                  display: none;
                }
                .info {
                  margin-left:0 !important;
                }      
      - entity: number.solarcharger_global_defaults_charge_limit_sunday
        name: Sunday
        card_mod:
          style:
            hui-generic-entity-row:
              $: |
                state-badge {
                  display: none;
                }
                .info {
                  margin-left:0 !important;
                }      
      - entity: button.solarcharger_global_defaults_reset_charge_limit_and_time
        name: Reset charge limit and time
        card_mod:
          style:
            hui-generic-entity-row:
              $: |
                state-badge {
                  display: none;
                }
                .info {
                  margin-left:0 !important;
                }      
    show_header_toggle: false
    title: Limit
  - type: entities
    entities:
      - entity: time.solarcharger_global_defaults_charge_endtime_monday
        name: Monday
        card_mod:
          style:
            hui-generic-entity-row:
              $: |
                state-badge {
                  display: none;
                }
                .info {
                  margin-left:0 !important;
                }      
                div {
                  display: none;
                }
                .info {
                  margin-left:0 !important;
                }      
      - entity: time.solarcharger_global_defaults_charge_endtime_tuesday
        name: Tuesday
        card_mod:
          style:
            hui-generic-entity-row:
              $: |
                state-badge {
                  display: none;
                }
                .info {
                  margin-left:0 !important;
                }      
                div {
                  display: none;
                }
                .info {
                  margin-left:0 !important;
                }      
      - entity: time.solarcharger_global_defaults_charge_endtime_wednesday
        name: Wednesday
        card_mod:
          style:
            hui-generic-entity-row:
              $: |
                state-badge {
                  display: none;
                }
                .info {
                  margin-left:0 !important;
                }      
                div {
                  display: none;
                }
                .info {
                  margin-left:0 !important;
                }      
      - entity: time.solarcharger_global_defaults_charge_endtime_thursday
        name: Thursday
        card_mod:
          style:
            hui-generic-entity-row:
              $: |
                state-badge {
                  display: none;
                }
                .info {
                  margin-left:0 !important;
                }      
                div {
                  display: none;
                }
                .info {
                  margin-left:0 !important;
                }      
      - entity: time.solarcharger_global_defaults_charge_endtime_friday
        name: Friday
        card_mod:
          style:
            hui-generic-entity-row:
              $: |
                state-badge {
                  display: none;
                }
                .info {
                  margin-left:0 !important;
                }      
                div {
                  display: none;
                }
                .info {
                  margin-left:0 !important;
                }      
      - entity: time.solarcharger_global_defaults_charge_endtime_saturday
        name: Saturday
        card_mod:
          style:
            hui-generic-entity-row:
              $: |
                state-badge {
                  display: none;
                }
                .info {
                  margin-left:0 !important;
                }      
                div {
                  display: none;
                }
                .info {
                  margin-left:0 !important;
                }      
      - entity: time.solarcharger_global_defaults_charge_endtime_sunday
        name: Sunday
        card_mod:
          style:
            hui-generic-entity-row:
              $: |
                state-badge {
                  display: none;
                }
                .info {
                  margin-left:0 !important;
                }      
                div {
                  display: none;
                }
                .info {
                  margin-left:0 !important;
                }      
    show_header_toggle: true
    title: End time
columns: 2
title: Charge schedule
```

### Default charge limits

The default charge limit values are set here, ie.

Settings > Devices & services > SolarCharger > Global defaults > Configuration section > Monday default charge limit, etc.

Press the ["Reset charge limit and time" button](https://github.com/flashg1/SolarCharger/wiki/User-guide#charge-schedule) to apply the defaults when required.

<img width="400" height="526" alt="image" src="https://github.com/user-attachments/assets/7444f8e8-e50f-41bf-8212-0fdcd2189db1" />

```
type: entities
entities:
  - entity: number.solarcharger_global_defaults_default_charge_limit_monday
    name: Monday default charge limit
  - entity: number.solarcharger_global_defaults_default_charge_limit_tuesday
    name: Tuesday default charge limit
  - entity: number.solarcharger_global_defaults_default_charge_limit_wednesday
    name: Wednesday default charge limit
  - entity: number.solarcharger_global_defaults_default_charge_limit_thursday
    name: Thursday default charge limit
  - entity: number.solarcharger_global_defaults_default_charge_limit_friday
    name: Friday default charge limit
  - entity: number.solarcharger_global_defaults_default_charge_limit_saturday
    name: Saturday default charge limit
  - entity: number.solarcharger_global_defaults_default_charge_limit_sunday
    name: Sunday default charge limit
title: Default charge limits
```


## Diagnostic

<img width="354" height="559" alt="image" src="https://github.com/user-attachments/assets/963e7416-0a43-4cb8-8413-509cbd38a673" />

### Instance count
1 = Charger is running.  
0 = Charger stopped.  

### Share allocation
Share allocation is only relevant when instance count is 1.

1 = Charger is participating in power allocation.  
0 = Charger paused and receives theoretical power allocation as if it is participating in real power allocation, when in fact its share has already been distributed among non-paused chargers. The theoretical power allocation is used by the charger to determine if there is enough power to meet minimum workable power requirement should it exit the paused state.

### Self-depower today
Shows the number of times the device reduced power consumption or turned off by itself today. This is only applicable to devices that do not allow the user to set current, eg. a water heater with a thermostat. The device must provide an on/off switch entity and get charge current entity for this to work. The counter is reset to zero at midnight.

### Pause count
The total number of pauses per charge session.  The number is reset at the start of each charge session.

### Average pause duration
Average pause duration per charge session.  The number is reset at the start of each charge session.

### Last pause duration
Shows running pause duration.  The number is reset at the start of each charge session.

### Net allocated power sample size
The number of net allocated power updates captured during the "Power monitor duration" window.

### Net allocated power data set
Sensor to indicate whether data set is ready for use depending on duration of captured data.  Pause and un-pause charger decisions can only be made when the data set is ready for use.  Once set ready for the first time, the data set is considered to be ready if duration of captured data is above 80% of power monitor duration.

### Median net allocated power
The median of net allocated power.  See [Power monitor duration](https://github.com/flashg1/SolarCharger/wiki/User-guide#power-monitor-duration) for more information.

### Median net allocated power period
The median of net allocated power update period in seconds, and should be equivalent to the net power update period.

```
type: entities
entities:
  - entity: sensor.solarcharger_custom_hot_water_instance_count
    name: Instance count
  - entity: sensor.solarcharger_custom_hot_water_share_allocation
    name: Share allocation
  - entity: sensor.solarcharger_custom_hot_water_self_depower_today
    name: Self-depower today
  - entity: sensor.solarcharger_custom_hot_water_pause_count
    name: Pause count
  - entity: sensor.solarcharger_custom_hot_water_average_pause_duration
    name: Average pause duration
  - entity: sensor.solarcharger_custom_hot_water_last_pause_duration
    name: Last pause duration
  - entity: sensor.solarcharger_custom_hot_water_net_allocated_power_sample_size
    name: Net allocated power sample size
  - entity: sensor.solarcharger_custom_hot_water_net_allocated_power_data_set
    name: Net allocated power data set
  - entity: sensor.solarcharger_custom_hot_water_median_net_allocated_power
    name: Median net allocated power
  - entity: sensor.solarcharger_custom_hot_water_median_net_allocated_power_period
    name: Median net allocated power period
title: Hot water diagnostic
```



# Automation cannot be triggered

The Tesla triggers and conditions are slow to update unless car is polled often. Polling too often can drain the car battery. So might have to wait up to 15 minutes for the conditions to refresh and the triggers to work. Please see below for a number of possible work-arounds.

Possible work-arounds:

- Plug in the charger and then press the "Wake up" button follow by the "Force data update" button.
- Install the "Ping" integration to ping car, then assign the ping entity to "Device presence sensor" and turn on "Device presence trigger" in local device config.  This will wake up car and force update HA on first ping response.

Please see [this](https://github.com/alandtse/tesla/wiki/Polling-policy) for more info.


# Use "Ping" to detect car and update HA to get latest status
Install the "Ping (ICMP)" integration, and then configure it to ping the static IP address of your car.  Don't use the car host name since HA can take up to 10 minutes to resolve the host name.  Assign the ping entity to "Device presence sensor" and turn on "Device presence trigger" in local device config.  The first ping response will wake up car and force update HA on latest status.  Car will respond to ping as long as car is awake.  It will only retry 15 times to update HA to see if the charger is connected or switched on, sleeping 60 seconds before each retry.

The following automation is no longer required and is here for your information only.  It has been replaced by the "Device presence trigger".
```
alias: [YourEvName] presence update
description: "Wake up car and force update HA if charger is plugged in within 15 minutes of first ping response."
triggers:
  - trigger: state
    entity_id:
      - binary_sensor.[YourEvIpAddress]
    to: "on"
conditions:
  - condition: state
    entity_id: binary_sensor.[YourEvChargerPluggedInSensor]
    state: "off"
actions:
  - action: button.press
    metadata: {}
    data: {}
    target:
      entity_id: button.wake_up
  - delay:
      hours: 0
      minutes: 0
      seconds: 40
      milliseconds: 0
  - repeat:
      sequence:
        - action: button.press
          metadata: {}
          data: {}
          target:
            entity_id: button.force_data_update
        - delay:
            hours: 0
            minutes: 1
            seconds: 0
            milliseconds: 0
      until:
        - condition: or
          conditions:
            - condition: state
              entity_id: binary_sensor.[YourEvChargerPluggedInSensor]
              state: "on"
            - condition: template
              value_template: "{{ repeat.index >= 15 }}"
mode: single
```

Please note that car can sometimes forget the WIFI network, in which case re-enter the WIFI password to join the network so that ping can work again.
