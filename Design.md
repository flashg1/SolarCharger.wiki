
## SolarCharger automation triggers

By design, there are only 3 triggers that can start this automation,

- On sunrise at specified elevation.
- When you plug in the charger.
- Next charge time trigger set by this automation to meet today or tomorrow's charge end time if set.  Note that today's charge end time has priority.

This will then switch on the charger once to begin the charging process. On sunset at specified elevation, or when it reaches the desired charge limit, it will then switch off the charger once to end the charging process. Please see [power monitor duration](https://github.com/flashg1/SolarCharger/wiki/User-guide#power-monitor-duration) to determine whether or not to pause or resume charging depending on available power. Charger is switched off when in paused state.

If "Sun trigger" is turned off, SolarCharger once started will continue to adjust current as long as there is surplus power (eg. from battery, wind turbine, etc.) irrespective of time of day.

If all triggers are turned off (ie. Plugin trigger, Sun trigger, Schedule charge), user can now program their own automation to start and stop charger without interference from SolarCharger to start or stop the charging process.


## How to guarantee car has minimum charge current when there is not enough solar electricity?
Turn on fast charge mode.  Do not confuse power offset with charger minimum current setting.  Power offset sets the maximum power from secondary power source (grid/battery) that can be used to charge car but is shared among all appliances of which the car charger has the lowest priority.


## Programmable sensor inputs
"Charger minimum current" and "Power offset" can be number helpers or template sensors that can be used to control charger power consumption according to time-of-use tariff, free charging period, etc.  The default entity can be overridden in,

Settings > Devices & services > SolarCharger > Settings (cog wheel) > select your device > select your new entity

See [example](https://github.com/flashg1/SolarCharger/wiki/Configuration#to-charge-at-maximum-current-between-specific-times).


## HA Tessie integration
HA [Tessie](https://www.home-assistant.io/integrations/tessie) and [Tesla Fleet](https://www.home-assistant.io/integrations/tesla_fleet/) APIs seemed to be using the same entity names.  See this [discussion](https://github.com/flashg1/evSolarCharger/discussions/12) for more info.


## Plug in your own custom API return codes!
If you select "Add custom device" to create a custom charger, you can program your own API return codes for the connect trigger states, connected states and charging states supported by your EV or charger specific API.

Don't forget to also enter the entities required to control the charger, eg. charger on/off switch, get/set charge current, etc.  Setting charger on/off switch entity is required as a minimum.  The control entities are defined here,

Settings > Devices & services > SolarCharger > Settings (cog wheel) > select your custom device > define your entities

