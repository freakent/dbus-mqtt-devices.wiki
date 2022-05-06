Here you can read how to use a Tasmota flashed device to act as pv-inverter.

### Requirements:
1. dbus-mqtt-devices [installed](https://github.com/freakent/dbus-mqtt-devices#Install-and-Setup) and running
2. [Tasmota](https://tasmota.github.io/docs/) flashed and configured device. Preferably an [ESP32](https://templates.blakadder.com/esp32.html). I will use a [Sonoff DUAL R3](https://templates.blakadder.com/sonoff_DUALR3.html) as main example. A ESP8266 is with small limitations also possible.

### Basics:
1. We have to get an "numeric device instance" from Victron DBus by publishing to `device/<client id>/DBus`
2. Read assigned "numeric device instance"
3. publish into the newly created pv-inverter

All that is done by [Rules](https://tasmota.github.io/docs/Rules) in Tasmota.

### Limitations:
* Right now there is no solution to send a "testament" to the dbus-mqtt-devices driver. So if you loose connection, the Victron system won't realize it.

### Get Tasmota to act like an Victron recognized pv-inverter
1. Connect Tasmota to Victron Broker
   * Configuration > Configure MQTT
      * Host: `<Victron IP>`
2. Set Rule
   * Consoles > Console
      * minimal example where the solar modules are connected to Lout1 on an Sonoff DUAL R3. Copy the whole rule and paste it to the console, change <VRMdeviceID> and <phase[1,2,3]> to your needs, than press `Enter`. Activate Rule1 by typing `rule1 1`.
      ```
      Rule1 
        ON System#Init DO Backlog mem1 <VRMdeviceID>; mem3 <phase[1,2,3]>; SetOption129 1 ENDON
        ON mqtt#connected DO Backlog Subscribe DBusInfo, device/%deviceid%/DBus; Publish device/%deviceid%/Status {"clientId":"%deviceid%","connected":1,"version":"v1.0 ALPHA","services":{"wr":"pvinverter"}} ENDON
        ON Event#DBusInfo#deviceInstance#wr DO mem2 %value% ENDON
        ON Energy#Power[1] DO Backlog Publish W/%mem1%/pvinverter/%mem2%/Ac/Power {"value": %value%}; Publish W/%mem1%/pvinverter/%mem2%/Ac/L%mem3%/Power {"value": %value%} ENDON
      ```
     * What happens:
        * After system init
           * mem1 will be set to your VRM device ID, for example `7687sadiusad7`
           * mem3 will be set to the phase where the solar pannels are installed on, for example `2`
           * SetOption129 tells Tasmota to calculate the totalEnergy for `Lout<x>` separately.
        * After the MQTT connection is established
           * Tasmota subscribes to `device/%deviceid%/DBus`, where `%deviceid%` is the automatically generated unique Tasmota deviceID
           * Tasmota publishes to the topic `device/%deviceid%/Status` with the payload `{"clientId":"%deviceid%","connected":1,"version":"v1.0 ALPHA","services":{"wr":"pvinverter"}}`
        * [...] <After the Victron system generated the> 