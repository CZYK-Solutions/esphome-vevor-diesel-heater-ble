# Vevor Diesel Heater – ESPHome Package

> [!WARNING]
> Exposed controls, sensors, scripts, etc... might be unstable due to ongoing v0 development . Use at your own risk.

## Hardware overview

- **Board**: ESP32 with bluetooth (e.g., M5Stack [AtomS3](https://shop.m5stack.com/products/atoms3-lite-esp32s3-dev-kit))
- **Diesel Heater**: [VEVOR Air Diesel Heater 12V 8KW](https://www.vevor.nl/diesel-verwarmer-c_10321/vevor-air-diesel-standkachel-12v-8kw-luchtverwarmer-air-diesel-diesel-standkachel-luchtverwarmer-0-16-0-62-l-uur-dieselkachel-met-lcd-display-afstandsbediening-bluetooth-app-p_010679003839)

## Getting started

Please make sure there is no active BLE connection to the heater from other devices (e.g., smartphone app).

1. Install ESPHome (Home Assistant add-on or ESPHome CLI).
2. Create or select a new ESPHome device (e.g., `diesel-heater.yaml`).
3. Flash the device once over USB to enable OTA updates.

### Add the package to your ESPHome config

Your device config can simply include the package from this repository.  
See the example below for the required `packages` and `substitutions` keys.

```yaml
substitutions:
  # The Mac address of your heater's BLE module (use nRF Connect app to find it)
  mac_address: "AA:BB:CC:DD:EE:FF"

packages:
  base: github://CZYK-Solutions/esphome-vevor-diesel-heater-ble/esphome.yaml@release/v0
```

Flash the device. It should connect to your heater and start reporting in Home Assistant automatically

### Diesel flow and consumption sensors (Vevor 8kW)

For the Vevor 8kW heater profile, estimated diesel flow and total consumption are included by default as a bonus.

### With a thermostat: heater-control.yaml

For a climate card in Home Assistant, add this driver to
[esphome-diesel-heater-climate](https://github.com/CZYK-Solutions/esphome-diesel-heater-climate),
with `heater-control.yaml` next to `esphome.yaml`:

```yaml
substitutions:
  mac_address: "AA:BB:CC:DD:EE:FF"
  # The driver comes from this package, not the dummy of the climate package.
  driver: none

packages:
  climate:
    url: https://github.com/CZYK-Solutions/esphome-diesel-heater-climate
    files: [esphome.yaml]
  heater:
    url: https://github.com/CZYK-Solutions/esphome-vevor-diesel-heater-ble
    files: [esphome.yaml, heater-control.yaml]
    ref: release/v0
```

`heater-control.yaml` holds everything about the Vevor that the thermostat needs, so the
climate package stays heater-agnostic: the heater's own room sensor as the thermostat's
fallback, the driver's controls hidden behind the climate card, and the diesel sensors
`diesel_flow_rate` and `diesel_consumption` of the climate package. Leave it out when you use
the driver on its own.

## What the package includes

The package defined in `esphome.yaml` sets several Controls, Sensors and Diagnostics entities to monitor and control the 
heater via BLE:

It also includes diesel-related sensors for estimated flow rate and cumulative consumption.

### Sensors

- `Heater Room Temperature`
- `Heater Burner Temperature`
- `Heater Target Temperature`
- `Heater Target Power`
- `Heater Battery Voltage`
- `Heater Burner Altitude`
- `Heater Speed`
- `Heater Burner Error Code`
- `Heater Burner Error`: the error code in words
- `Heater Diesel Flow Rate`
- `Diesel Consumption`

Additional debug BIT sensors are available and disabled by default.

<table>
  <tr>
    <th>Controls</th>
    <th>Sensors</th>
    <th>Diagnostics</th>
  </tr>
  <tr>
    <td valign="top"><img src="docs/Controls.png" alt="Controls" width="300"></td>
    <td valign="top"><img src="docs/Sensors.png" alt="Sensors" width="300"></td>
    <td valign="top"><img src="docs/Diagnostics.png" alt="Diagnostics" width="300"></td>
  </tr>
</table>

You may further automate and customize the heater using available scripts according to the Interface mentioned below.

## Controlling the Heater

- **Heater Power**: Switch the heater on or off.
- **Heater Control Mode**: Choose between temperature-based or power-level-based control.
- **Heater Target Temperature**: Set your desired room temperature.
- **Heater Target Power**: Set the heater’s output power (0–100%).

## Available Scripts

| Script                   | Description                                 | Parameters                |
|--------------------------|---------------------------------------------|---------------------------|
| `heater_turn_on`         | Turn the heater on                          | None                      |
| `heater_turn_off`        | Turn the heater off                         | None                      |
| `heater_set_power`       | Set heating power level (0–100%)            | `percentage` _(int, 0–100)_ |
| `heater_set_temperature` | Set target temperature (°C, 8.0–36.0)       | `temperature` _(float)_   |


What each script sends to the heater:

```mermaid
flowchart LR
  on["heater_turn_on"] --> b1["BLE: power on<br/>only when it is off"]
  off["heater_turn_off"] --> b2["BLE: power off<br/>only when it is on"]
  p["heater_set_power(34)"] --> p1["turn on,<br/>mode Power"] --> p2["level round(34 / 10) = 3"] --> b3["BLE: target 3<br/>only on a change"]
  p -. "0 %" .-> off
  t["heater_set_temperature(19.6)"] --> t1["turn on,<br/>mode Temperature"] --> t2["20 °C, kept within 8-36"] --> b4["BLE: target 20<br/>only on a change"]
  poll["every 5 s"] --> b5["BLE: ask for status"] --> sens["Sensors: room and burner<br/>temperature, level, voltage, error"]
```

These four scripts are the heater contract of
[heater-control](https://github.com/CZYK-Solutions/heater-control/blob/main/docs/contract.md).
Anything that speaks that contract can drive this heater.

The driver also states its levels in the global `heater_levels`: 0 (off), then 10 to 100 %
in ten equal steps. Alternating (PWM) from heater-control uses them to switch between two
neighbouring levels, so the heater can average 34 % with levels 3 and 4.

## Thermal guard

The heater cuts out by itself with error 5 (overheating) when its burner reaches about
280 °C; a cold start on 100 % gets there within minutes. The driver guards against that, so
every controller on top is protected:

```mermaid
flowchart TD
  b["every 5 s:<br/>burner temperature"] --> c{"above<br/>Guard Start?"}
  c -- no --> free["cap rises 6 %/min<br/>back to 100 %"]
  c -- yes --> cap["cap slides from 100 %<br/>to Hard Power at Guard Hard"]
  cap --> sp["heater_set_power:<br/>never above the cap"]
  cap --> lvl["Power mode: a level<br/>above the cap is lowered"]
  cap --> rep["heater_power_available<br/>= the cap"]
  free --> rep
```

| Entity | Default | What |
| --- | --- | --- |
| Climate Thermal Guard Start | 260 °C | above this the cap goes down |
| Climate Thermal Guard Hard | 270 °C | at this the cap is Hard Power |
| Climate Thermal Guard Hard Power | 50 % | the cap at Guard Hard and above |
| Climate Thermal Guard Cap | | the cap now; unknown while there is none |
| Heater Power Available | | what the heater can deliver now, in %: the cap, 100 without one, 0 during self-test and ignition (the heater ignites on its highest level whatever is asked) |

In Temperature mode the heater picks its own level, so the guard cannot cap it there. The
sensor `heater_power_available` is a report of the heater-control contract: its PI stops the
integral from growing while its request reaches it, so the room does not overshoot once the
burner has cooled.

## Related

- [esphome-diesel-heater-climate](https://github.com/CZYK-Solutions/esphome-diesel-heater-climate):
  a thermostat on top of this driver (with `heater-control.yaml`), ready to use as a climate
  card in Home Assistant.
- [heater-control](https://github.com/CZYK-Solutions/heater-control): the generic thermostat
  and the contract, for any heater.
- [Heater control: one layer for any heater](https://solutions.czyk.nl/projects/heater-control/): how the pieces fit, on CZYK. Solutions.

## Limitations

> [!IMPORTANT]
> - It only supports °C.

## DISCLAIMER

> [!CAUTION]
> This project is provided for **educational purposes only**. It is not affiliated with or endorsed by Vevor or any related manufacturers.
>
> By using this configuration, you acknowledge and agree that:
>
> - You are fully responsible for the correct and safe operation of your own hardware.
> - Improper configuration or usage **may damage equipment** or lead to **fire hazards or health risks**.
> - This software is provided **“as is”, without warranty** of any kind — express or implied.
> - You use this at your own risk.

## Coffee?

If you find this project useful, consider buying me a coffee to support further development!

<a href="https://www.buymeacoffee.com/czyk" target="_blank">
  <img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me A Coffee" height="40">
</a>

## Thanks
- [iotmaestro/vevor-heater-ble](https://github.com/iotmaestro/vevor-heater-ble) for figuring out the BLE protocol. 
- [spin877/Bruciatore_BLE](https://github.com/spin877/Bruciatore_BLE) for writing similar projects that inspired this work.
