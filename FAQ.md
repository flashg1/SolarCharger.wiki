
## Which inverter brand and charger API you are using with evSolarCharger?
To help the community, please let people know your [inverter brand](https://github.com/flashg1/evSolarCharger/discussions/10) and [charger API](https://github.com/flashg1/evSolarCharger/discussions/8) you got working with evSolarCharger.

## Interesting discussion from PVi1 on 3 phase charger voltage
See this [thread](https://github.com/flashg1/TeslaSolarCharger/issues/18).

## How to work-around limits with number of Tesla API calls?
Use Bluetooth Low Energy (BLE) device for local control of Tesla without cloud. See [tesla-local-control/tesla_ble_mqtt_docker](https://github.com/tesla-local-control/tesla_ble_mqtt_docker)
installation [note](https://shankarkumarasamy.blog/2024/01/28/tesla-developer-api-guide-ble-key-pair-auth-and-vehicle-commands-part-3/).
Similar suggestion from this [thread](https://github.com/flashg1/TeslaSolarCharger/issues/22#issuecomment-2475996057).
See [note](https://github.com/pkuehnel/TeslaSolarCharger#install-and-setup-ble-api) from pkuehnel on Bluetooth device placement.  Try [evSolarCharger](https://github.com/flashg1/evSolarCharger), select "Tesla BLE MQTT API" and set "Wait status update" to 25 seconds.

## evSolarCharger exits with charger not ready when using "Tesla BLE MQTT API"
Set "Wait status update" to 25 seconds if using "Tesla BLE MQTT API".

## How to change Tesla Fleet API update frequency?
See [vehicle sleep](https://www.home-assistant.io/integrations/tesla_fleet/#vehicle-sleep) for [polling](https://www.home-assistant.io/common-tasks/general/#defining-a-custom-polling-interval) and [cost](https://alerts.home-assistant.io/alerts/tesla_fleet/).  See [suggestion](https://github.com/flashg1/evSolarCharger/wiki/Configuration#tesla-fleet-api-charging-status-not-up-to-date).

## How to change Enphase update frequency?
See [this](https://www.home-assistant.io/integrations/enphase_envoy#data-polling-interval).

## How to adjust current if using OCPP charger?
Please read [this](https://github.com/lbbrhzn/ocpp/wiki/Charge_automation).

## What are valid values for Tesla car charge limit?
Between 50% and 100% inclusive.

## Tesla 12V battery
See [here](https://tesla-info.com/blog/tesla-flat-battery.php).
