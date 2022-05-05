Here you can read how to use a Tasmota flashed device to act as pv-inverter.

### Requirements:
1. dbus-mqtt-devices installed and running
2. Tasmota flashed and configured device. Preferably an ESP32. I will use a Sonoff DUAL R3 as main example. A ESP8266 is with small limitations also possible.

### Basics:
1. We have to get an "numeric device instance" from Victron DBus by publishing to `device/<client id>/DBus`
2. Read assigned "numeric device instance"
3. publish into the newly created pv-inverter

All that is done by Rules.

### Limitations:
* Right now there is no solution to send a "testament" to the dbus-mqtt-devices driver. So if you loose connection, the Victron system won't realize it.

### Lets get started
1. Connect Tasmota to Victron Broker
   * Configuration > Configure MQTT
      * Host: `<Victron IP>`
2. Set Rule
   * Consoles > Console
      * minimal example. Solar modules on channel 1.
      ```
      Rule1 
        ON System#Init DO Backlog mem1 <VRMdeviceID>; mem3 <phase[1,2,3]>; SetOption129 1 ENDON
        ON mqtt#connected DO Backlog Subscribe DBusInfo, device/%deviceid%/DBus; Publish device/%deviceid%/Status {"clientId":"%deviceid%","connected":1,"version":"v1.0 ALPHA","services":{"wr":"pvinverter"}} ENDON
        ON Event#DBusInfo#deviceInstance#wr DO mem2 %value% ENDON
        ON Energy#Power[1] DO Backlog Publish W/%mem1%/pvinverter/%mem2%/Ac/Power {"value": %value%}; Publish W/%mem1%/pvinverter/%mem2%/Ac/L%mem3%/Power {"value": %value%} ENDON
      ```