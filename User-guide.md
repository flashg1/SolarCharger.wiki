## GUI display examples

### Tesla style power card

https://github.com/reptilex/tesla-style-solar-power-card

![image](https://github.com/user-attachments/assets/68bad058-e8b6-46b1-9208-a4d300152344)

```
type: custom:tesla-style-solar-power-card
name: Power usage
show_w_not_kw: 1

# 3 flows between bubbles
grid_to_house_entity: sensor.grid_power_import
generation_to_grid_entity: sensor.grid_power_export
generation_to_house_entity: sensor.solar_power_consumption

# Optional appliance 1: EV
appliance1_consumption_entity: sensor.tesla23m3_home_charger_power
appliance1_extra_entity: sensor.battery

# Optional appliance 2: hot water
appliance2_consumption_entity: sensor.hotwater_bottom_element_power
appliance2_extra_entity: sensor.hotwater_top_element_power

# Optional 3 main bubble icons for clickable entities
grid_entity: sensor.main_power_net
grid_extra_entity: sensor.grid_power_net_1_minute_moving_average
house_entity: sensor.envoy_[YourEnvoyId]_current_power_consumption
# Watch this for car charge limit change
house_extra_entity: number.charge_limit
generation_entity: sensor.solar_power_production
generation_extra_entity: sensor.solar_power_production_5_minute_moving_average
```

### Charge control

<img width="496" height="420" alt="image" src="https://github.com/user-attachments/assets/35505ce6-9027-4e8a-be97-60581d2f0c90" />

#### Allocated power
Allocated power = Net power * (Allocation weight / Total weight)

#### Charge
Switch on to start charging, and switch off to stop charging.  The "Charge" switch shows whether charging is in progress.

#### Fast charge mode
Charge at max current.  Default is to charge using surplus solar electricity.

#### Next charge time
Schedule time for next charge session.

```
type: entities
entities:
  - entity: number.solarcharger_tesla_custom_tesla23m3_charger_allocated_power
    name: Allocated power
  - entity: switch.solarcharger_tesla_custom_tesla23m3_charge
    name: Charge
  - entity: switch.solarcharger_tesla_custom_tesla23m3_fast_charge_mode
    name: Fast charge mode
  - entity: datetime.solarcharger_tesla_custom_tesla23m3_next_charge_time
    name: Next charge time
  - entity: number.solarcharger_tesla_custom_tesla23m3_charger_power_allocation_weight
    name: Power allocation weight
  - entity: button.solarcharger_global_defaults_reset_charge_limit_and_time
    name: Reset charge limit and time
title: Tesla23m3 control
show_header_toggle: false
```

### Charge config

<img width="496" height="708" alt="image" src="https://github.com/user-attachments/assets/2a5d9ca7-e893-4d96-ad18-140ac29f24ff" />

#### Power allocation weight
Used to calculate allocated power.  Value must be 1 or greater.  See above.

#### Plugin trigger
Enable or disable the act of plugging in the device to trigger the charge.

#### Sun trigger
Enable or disable the use of sunrise at start elevation to trigger the charge.

#### Schedule charge
Enable or disable the use of weekly schedule and charge limit settings.

#### Poll charger update
Enable this if third-party charger integration requires polling for updates and does not provide a polling button.

#### Max charge speed
This is used to calculate the time required to charge the device for just-in-time charge scheduling.

#### Calibrate max charge speed
Charges at max current until there is a 4% increase in current state of charge.  The collected data will be used to set the max charge speed (%/hour).

```
type: entities
entities:
  - entity: number.solarcharger_tesla_custom_tesla23m3_charger_max_current
    name: Max current
  - entity: number.solarcharger_tesla_custom_tesla23m3_charger_min_current
    name: Min current
  - entity: number.solarcharger_tesla_custom_tesla23m3_charger_min_workable_current
    name: Min workable current
  - entity: number.solarcharger_tesla_custom_tesla23m3_chargee_max_charge_limit
    name: Max charge limit
  - entity: number.solarcharger_tesla_custom_tesla23m3_chargee_min_charge_limit
    name: Min charge limit
  - entity: switch.solarcharger_tesla_custom_tesla23m3_plugin_trigger
    name: Plugin trigger
  - entity: switch.solarcharger_tesla_custom_tesla23m3_sun_trigger
    name: Sun trigger
  - entity: switch.solarcharger_tesla_custom_tesla23m3_schedule_charge
    name: Schedule charge
  - entity: switch.solarcharger_tesla_custom_tesla23m3_poll_charger_update
    name: Poll charger update
  - entity: number.solarcharger_tesla_custom_tesla23m3_charger_max_speed
    name: Max charge speed
  - entity: switch.solarcharger_tesla_custom_tesla23m3_calibrate_max_charge_speed
    name: Calibrate max charge speed
title: Tesla23m3 config
show_header_toggle: false
```

### Charge limit 7 days schedule
Remove left margins for icon and name in order to fit time into 2-column Grid card.  (Note that your HA login profile has configuration for time format, ie. either 24 or 12 hour time format.)

![image](https://github.com/user-attachments/assets/0352b5ba-7190-451a-b5a9-ad76781ff5f1)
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
title: SolarCharger
```


#### Create permanent scene to set charge limit defaults
Settings > Automations and scenes > Scenes > Create scene, eg.
```
Name: [YourEvName]_charge_limit_defaults
Entities:
 input_number.[YourEvName]_charge_limit_monday
 input_number.[YourEvName]_charge_limit_tuesday
 input_number.[YourEvName]_charge_limit_wednesday
 input_number.[YourEvName]_charge_limit_thursday
 input_number.[YourEvName]_charge_limit_friday
 input_number.[YourEvName]_charge_limit_saturday
 input_number.[YourEvName]_charge_limit_sunday
 input_datetime.[YourEvName]_charge_completion_time_monday
 input_datetime.[YourEvName]_charge_completion_time_tuesday
 input_datetime.[YourEvName]_charge_completion_time_wednesday
 input_datetime.[YourEvName]_charge_completion_time_thursday
 input_datetime.[YourEvName]_charge_completion_time_friday
 input_datetime.[YourEvName]_charge_completion_time_saturday
 input_datetime.[YourEvName]_charge_completion_time_sunday

```
Note: Use scene editor to modify defaults.

#### Button to restore charge limit defaults
Create the button, eg
```
input_button.[YourEvName]_charge_limit_restore_defaults
```
Create automation for the button, eg.
```
alias: [YourEvName] charge limit restore defaults
description: Restore [YourEvName] charge limit defaults on button press.
triggers:
  - trigger: state
    entity_id:
      - input_button.[YourEvName]_charge_limit_restore_defaults
conditions: []
actions:
  - action: scene.turn_on
    target:
      entity_id: scene.[YourEvName]_charge_limit_defaults
    data: {}
mode: single
```


## Automation cannot be triggered

The Tesla triggers and conditions are slow to update unless car is polled often. Polling too often can drain the car battery. So might have to wait up to 15 minutes for the conditions to refresh and the triggers to work. Please see below for a number of possible work-arounds.

Possible work-arounds:

- Run the automation manually by selecting the automation and then select "Run Actions".
- Plug in the charger and then press the "Wake up" button follow by the "Force data update" button.
- Create a button to manually start the automation.  See [below](https://github.com/flashg1/evSolarCharger/wiki/User-guide#how-to-create-a-button-in-ha-for-manually-starting-the-automation).
- Install the "Ping" integration to ping car, and then run an [automation](https://github.com/flashg1/evSolarCharger/wiki/User-guide#use-ping-to-detect-car-and-trigger-automation-to-get-latest-status) to wake up car and force update HA on first ping response.

Please see [this](https://github.com/alandtse/tesla/wiki/Polling-policy) for more info.


## Use "Ping" to detect car and trigger automation to get latest status
Install the "Ping (ICMP)" integration, and then configure it to ping the static IP address (don't use the host name since HA can take up to 10 minutes to resolve the host name) of your car.  The first ping response will trigger the following automation to wake up car and force update HA on latest status.  Car will respond to ping as long as car is awake.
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
