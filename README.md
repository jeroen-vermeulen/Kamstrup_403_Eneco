# Reading a Kamstrup Multical 403 (Eneco heat meter) into Home Assistant

This describes how we got a Kamstrup Multical 403 heat meter (the one installed by Eneco, wired M-Bus, not wireless) reporting into Home Assistant, including the GJ and L/h values that the meter's own display shows but that the raw M-Bus data doesn't give you directly.

## Hardware

An M-Bus-to-USB converter, connected to the meter's wired M-Bus terminals and to a USB port on the Home Assistant host (in our case a Raspberry Pi). The specific converter used was this one from AliExpress:

https://nl.aliexpress.com/item/1005008279574548.html

It shows up as a USB serial adapter using the common CH340 chipset, exposed under `/dev/serial/by-id/usb-1a86_USB_Serial-if00-port0`.

## Wiring

The meter has a Kamstrup wired M-Bus module (DK-8660, module type HC-003-21) built into the connection compartment. It exposes a labeled terminal strip with pulse outputs (16–19), an FET output (24/25), and a separate M-Bus pair also labeled 24/25 — it's this second, M-Bus-labeled pair that the M-Bus-to-USB converter's two wires connect to (M-Bus has no polarity, so it doesn't matter which of the two wires goes to which terminal). QR code and serial number in the photo below are blanked out since they're specific to this meter.

![Kamstrup wired M-Bus module with the M-Bus connection terminals highlighted](images/kamstrup-mbus-module-wiring.jpg)

## Add-on: wmbusmeters

We used the wmbusmeters Home Assistant add-on to talk to the meter and publish readings to MQTT.

### Add-on configuration

```
wmbusmeters config location: /config/wmbusmeters
```

```
device: MAIN=/dev/serial/by-id/usb-1a86_USB_Serial-if00-port0:mbus:2400
donotprobe: /dev/ttyAMA0
format: json
logfile: /dev/stdout
loglevel: normal
logtelegrams: false
shell: /wmbusmeters/mosquitto_pub.sh "wmbusmeters/$METER_NAME" "$METER_JSON"
```

Notes on a couple of these fields:

`device` tells wmbusmeters which serial port to use, at 2400 baud (`mbus:2400`), which is the standard wired M-Bus speed for this meter.

`donotprobe: /dev/ttyAMA0` stops wmbusmeters from also trying to probe the Pi's onboard UART, which is normally reserved for the system console/Bluetooth and would otherwise cause conflicts.

`shell` runs a script that publishes each meter's JSON payload to an MQTT topic named after the meter (`wmbusmeters/<meter name>`), which is what Home Assistant's MQTT sensors subscribe to.

### Meter configuration

```
driver: multical403:MAIN:mbus
id: p1
key: (blank)
name: kamstrup_403
pollinterval: 10s
```

The `key` field is left blank. Unlike wireless M-Bus, which is normally AES-encrypted and needs a key from the meter operator, this wired M-Bus connection is unencrypted, so no key is required.

The `driver` string `multical403:MAIN:mbus` ties the meter to the `MAIN` device defined above and tells wmbusmeters which decoder to use for the Kamstrup Multical 403.

### Confirming it's working

On startup, the add-on log should show the meter being registered and wmbusmeters starting to poll it:

```
Adding meter-0001 ...
Started config MAIN=mbus on /dev/serial/by-id/usb-1a86_USB_Serial-if00-port0
```

From there, `mosquitto_pub.sh` publishes a JSON payload to `wmbusmeters/kamstrup_403` every poll interval (10 seconds in our case), containing fields such as `total_energy_consumption_kwh`, `total_volume_m3`, `t1_temperature_c`, `t2_temperature_c`, `power_kw`, `volume_flow_m3h`, and `status`.

## MQTT sensors (`mqtt_sensors.yaml`)

The raw MQTT payload reports energy in kWh and flow in m³/h, but the meter's own front display shows GJ (the billing unit for heat energy in the Netherlands) and L/h. Rather than re-reading the M-Bus data differently, it's simplest to derive those units from the values wmbusmeters already gives us:

1 kWh = 0.0036 GJ (since 1 kWh = 3.6 MJ and 1 GJ = 1000 MJ), and 1 m³/h = 1000 L/h.

```yaml
- name: "Kamstrup 403 Energy GJ"
  unique_id: kamstrup_403_energy_gj
  state_topic: "wmbusmeters/kamstrup_403"
  value_template: "{{ '%.3f' | format(value_json.total_energy_consumption_kwh | float * 0.0036) }}"
  unit_of_measurement: "GJ"
  device_class: energy
  state_class: total_increasing
- name: "Kamstrup 403 Energy"
  unique_id: kamstrup_403_energy
  state_topic: "wmbusmeters/kamstrup_403"
  value_template: "{{ value_json.total_energy_consumption_kwh }}"
  unit_of_measurement: "kWh"
  device_class: energy
  state_class: total_increasing
- name: "Kamstrup 403 Volume"
  unique_id: kamstrup_403_volume
  state_topic: "wmbusmeters/kamstrup_403"
  value_template: "{{ value_json.total_volume_m3 }}"
  unit_of_measurement: "m³"
  device_class: water
  state_class: total_increasing
- name: "Kamstrup 403 Flow"
  unique_id: kamstrup_403_flow
  state_topic: "wmbusmeters/kamstrup_403"
  value_template: "{{ '%.1f' | format(value_json.volume_flow_m3h | float * 1000) }}"
  unit_of_measurement: "L/h"
  icon: mdi:water-pump
- name: "Kamstrup 403 Flow Temp"
  unique_id: kamstrup_403_t1
  state_topic: "wmbusmeters/kamstrup_403"
  value_template: "{{ value_json.t1_temperature_c }}"
  unit_of_measurement: "°C"
  device_class: temperature
- name: "Kamstrup 403 Return Temp"
  unique_id: kamstrup_403_t2
  state_topic: "wmbusmeters/kamstrup_403"
  value_template: "{{ value_json.t2_temperature_c }}"
  unit_of_measurement: "°C"
  device_class: temperature
- name: "Kamstrup 403 Power"
  unique_id: kamstrup_403_power
  state_topic: "wmbusmeters/kamstrup_403"
  value_template: "{{ value_json.power_kw }}"
  unit_of_measurement: "kW"
  device_class: power
- name: "Kamstrup 403 Status"
  unique_id: kamstrup_403_status
  state_topic: "wmbusmeters/kamstrup_403"
  value_template: "{{ value_json.status }}"
```

The `%.3f` / `%.1f` formatting forces a fixed number of decimals (3 for GJ, matching the meter's own display precision; 1 for L/h) rather than letting Jinja trim trailing zeros.

## Dashboard card

```yaml
type: entities
title: Kamstrup 403 Heat Meter
entities:
  - entity: sensor.kamstrup_403_energy_gj
    name: Energy (GJ)
  - entity: sensor.kamstrup_403_volume
    name: Volume
  - entity: sensor.kamstrup_403_flow
    name: Flow
  - entity: sensor.kamstrup_403_flow_temp
    name: Flow Temp
  - entity: sensor.kamstrup_403_return_temp
    name: Return Temp
  - entity: sensor.kamstrup_403_status
    name: Status
```

## Background: why the GJ/L·h values aren't in the raw M-Bus data directly

The Multical 403's wired M-Bus module sends heat energy using a standard M-Bus VIF code, and depending on how the meter's datagram profile is configured, that VIF can represent kWh, MWh, or GJ. In this setup wmbusmeters decodes and reports the value in kWh (`total_energy_consumption_kwh`) and the flow in m³/h (`volume_flow_m3h`), even though the physical meter display is set to show GJ and L/h. Since these are just different units for the same underlying reading, converting them in the sensor's `value_template` (rather than trying to change the meter's or wmbusmeters' configuration) is the simplest fix and keeps the numbers matching what's printed on the meter itself.
