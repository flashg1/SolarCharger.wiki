# General

## Which inverter brand and charger API you are using with SolarCharger?
To help the community, please let people know your [inverter brand](https://github.com/flashg1/SolarCharger/discussions/9) and [charger API](https://github.com/flashg1/SolarCharger/discussions/8) you got working with SolarCharger.

## Interesting discussion from PVi1 on 3 phase charger voltage
See this [thread](https://github.com/flashg1/TeslaSolarCharger/issues/18).

## Working with battery
Please see [this](https://github.com/flashg1/SolarCharger/discussions/9#discussioncomment-16657462), [this](https://github.com/flashg1/SolarCharger/issues/13) and [this](https://github.com/flashg1/SolarCharger/issues/26#issuecomment-4740353988) for reference.

## Update HA 15 times on presence detection
This will try to update HA to ensure charge cable connection state is correct. The objective is for plugged-in state to trigger the charge session, or to register the unplugged state on car leaving garage.  Please note that a charge session is triggered when cable changes from unplugged to plugged-in state.

With Tesla BLE, the car might have left too quickly before BLE can register the charge cable unplugged state. In that case, the next charge session cannot be triggered when the cable is connected again. So on re-entering garage, give some time for presence detection and cable unplugged state to register before plugging in the cable again.

The situation can be improved by,
- Before leaving garage, unplug cable first before doing anything else in order to give time for cable unplugged state to register.
- On entering garage, do everything else before plugging in the cable as the last step just in case the cable unplugged state was not registered previously.
- Increase the presence detection frequency. See [here](https://github.com/flashg1/SolarCharger/wiki/User-guide#use-ping-to-detect-car-and-update-ha-to-get-latest-status) for reference.

For Tesla BLE, cable connection state is updated by the "Force update charge" button.


# Tesla BLE MQTT

## How to work-around limits with number of Tesla API calls?
Use Bluetooth Low Energy (BLE) device for local control of Tesla without cloud. See [tesla-local-control/tesla_ble_mqtt_docker](https://github.com/tesla-local-control/tesla_ble_mqtt_docker)
installation [note](https://shankarkumarasamy.blog/2024/01/28/tesla-developer-api-guide-ble-key-pair-auth-and-vehicle-commands-part-3/).
Similar suggestion from this [thread](https://github.com/flashg1/TeslaSolarCharger/issues/22#issuecomment-2475996057).
See [note](https://github.com/pkuehnel/TeslaSolarCharger#install-and-setup-ble-api) from pkuehnel on Bluetooth device placement.  Try [SolarCharger](https://github.com/flashg1/SolarCharger), select Tesla BLE device.

## Tesla BLE MQTT device missing "Force update charge" button
Please enable the hidden entity in device diagnostic section. It is more efficient to use "Force update charge" instead of "Force update all".  [Reference](https://github.com/tesla-local-control/tesla_ble_mqtt_docker/tree/main?tab=readme-ov-file#note-regarding-polling--reading-of-state)

## Charger not ready when using "Tesla BLE MQTT" device
Set "Wait update HA" to 25 seconds if using "Tesla BLE MQTT" device.  Also check responsiveness of the device, ie. check BLE communication lacks.  Try longer waiting time if 25 seconds is not long enough.

Note that BLE connections from phones can also interfere with connection from "Tesla BLE MQTT" device.  May be try disabling Bluetooth on phones to see if it makes any difference.

# ESPHome Tesla BLE

## PedroKTFC's ESPHome Tesla BLE plug-in trigger is not working
Please use esphome-tesla-ble v2026.2.1 or above, and then enable following hidden sensor,
```
sensor.[name]_charge_port_latch_state
```

# Tesla Fleet

## How to change Tesla Fleet API update frequency?
Please try turning on the "Poll charger update" switch.

See [vehicle sleep](https://www.home-assistant.io/integrations/tesla_fleet/#vehicle-sleep) for [polling](https://www.home-assistant.io/common-tasks/general/#defining-a-custom-polling-interval) and [cost](https://alerts.home-assistant.io/alerts/tesla_fleet/).  See [suggestion](https://github.com/flashg1/SolarCharger/wiki/Configuration#tesla-fleet-api-charging-status-not-up-to-date).

## Should I install Tesla Fleet, Tessie and Teslemetry all at once on the same HA instance?
No. Choose only one of them because they create entities with the same names, ie. *,  *_2, *_3.  Please delete all these integrations and then reinstall only one of them.  See this [discussion](https://github.com/flashg1/evSolarCharger/discussions/12) for more info.

# Tesla general

## Name your Tesla car
Please name your car using the official Tesla mobile app, ie.

Menu > My products > Select your car > Edit

Please reboot Home Assistant for the name to take affect.

Otherwise will fail to add charger with following error, ie.

<img width="940" height="510" alt="image" src="https://github.com/user-attachments/assets/9accf519-e39e-4428-a134-3769a2364b71" />

## What are valid values for Tesla car charge limit?
Between 50% and 100% inclusive.

## Tesla 12V battery
See [here](https://tesla-info.com/blog/tesla-flat-battery.php).


# OCPP

## HA OCPP central server config
If using OCPP charger, configure your charger to point to your HA OCPP central server, eg. ws://homeassistant.local:9000

## How to adjust current if using OCPP charger?
Please read [this](https://github.com/lbbrhzn/ocpp/wiki/Charge_automation).

## How to set vehicle state of charge entity?
If the vehicle state of charge (SOC) entity is available on HA, then set it in SC using,

Settings > Devices & services > SolarCharger > Settings (cog wheel) > Select your OCPP charger > Set your charge control entities (see below) > Submit

```
Charge control entities
-----------------------
Device state-of-charge sensor:  Your vehicle SOC sensor entity
```

## Working with multiple OCPP chargers
Easiest way is to use single instance of OCPP central server to manage all charger instances (see screenshot). If using one instance of central server per charger, most likely will need separate key files for each instance of central server, otherwise OCPP will only send change current commands to the last created charger instance.

<img width="554" height="551" alt="image" src="https://github.com/user-attachments/assets/3687fbf2-6026-477e-9bdd-ae83bfae212b" />


# Enphase

## How to change Enphase update frequency?
See [this](https://www.home-assistant.io/integrations/enphase_envoy#data-polling-interval).

