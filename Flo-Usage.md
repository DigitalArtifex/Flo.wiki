# Printer Overview
![](https://github.com/DigitalArtifex/Flo/blob/main/data/screenshots/flo_redesign.png)

The `Printer Overview` provides a quick way to track the current temperatures and power consumption* of all configured heaters as well as the overall printer status.

## UI Elements

<details>
<summary>Heaters List</summary>

| Heaters List |
|--------------|
| <img src=https://github.com/DigitalArtifex/Flo/blob/main/data/screenshots/wiki/overview/heaters.png /> |
| Shows a list of all heaters and their current on/off status |

</details>
<details>
<summary>Power Graph</summary>

| Power Graph  |
|--------------|
| <img src=https://github.com/DigitalArtifex/Flo/blob/main/data/screenshots/wiki/overview/power_graph.png /> |
| Shows the current power draw of each heater over time |

</details>

<details>
<summary>Power Breakdown</summary>

| Power Breakdown |
|-----------------|
| <img src=https://github.com/DigitalArtifex/Flo/blob/main/data/screenshots/wiki/overview/power_breakdown.png /> |
| <p><b>Current Power:</b> The instantaneous power draw of all heaters</p><p><b>Average Power:</b> This is the average power draw of all heaters (including off time) for the current month**</p><p><b>Total Power:</b> This is the total kWh draw of all heaters for the current month**</p> |

</details>

<details>
<summary>Printer Status</summary>

| Printer Status |
|----------------|
| <img src=https://github.com/DigitalArtifex/Flo/blob/main/data/screenshots/wiki/overview/status.png /> |
| <p><i>The overall printer status. If there are any configuration issues, the message will be displayed here |

</details>

<details>
<summary>Temperature Graph</summary>

| Temperature Graph |
|-------------------|
| <img src=https://github.com/DigitalArtifex/Flo/blob/main/data/screenshots/wiki/overview/temperature_graph.png /> |
| <p>Shows the current temperature of each heater over time</p> |

</details>

*The power profile needs to be setup in order to accurately track consumption. This can be set by editing the printer details on the `Application Settings Page`

**Average and Total power consumption is only tracked while the app is active and connected.

# Extruder Controls
![](https://github.com/DigitalArtifex/Flo/blob/main/data/screenshots/extruder_control.png)

Flo will create an individual Extruder Toolbox Page for each configured extruder. 

## UI Elements
<details>
<summary>Temperature Graph</summary>

| Temperature Graph |
|-------------------|
| ![](https://github.com/DigitalArtifex/Flo/blob/main/data/screenshots/wiki/extruder/temperature.png) |
| <p>Shows the current temperature of the extruder over time</p> |

</details>

<details>
<summary>Extruder Settings</summary>

| Temperature Graph |
|:-------------------:|
| ![](https://github.com/DigitalArtifex/Flo/blob/main/data/screenshots/wiki/extruder/settings.png) |
| <p>Allows you to set the temperature, pressure advance and smooth time. This action does not call SAVE_CONFIG</p> |

</details>

<details>
<summary>Extruder Tools</summary>

| Tool Selector     |
|-------------------|
| ![](https://github.com/DigitalArtifex/Flo/blob/main/data/screenshots/wiki/extruder/tools.png) |
| <p>Commonly used extruder functions. Tools are covered individually in the Extruder Tools Section</p> |

</details>

<details>
<summary>Extruder Details</summary>

| Details |
|:-------------------:|
| ![](https://github.com/DigitalArtifex/Flo/blob/main/data/screenshots/wiki/extruder/details.png) |
| <p>Important details about the state and configuration of the extruder</p> |

</details>
<details>
<summary>Spoolman Data</summary>

<i>Spoolman support is not yet implemented in QKlipper</i>

</details>
<details>
<summary>Extruder Gauges</summary>

| Status Gauges |
|:-------------------:|
| ![](https://github.com/DigitalArtifex/Flo/blob/main/data/screenshots/wiki/extruder/gauges.png) |
| <p>Shows the current temperature and power state of the extruder and the power of the associated fan</p> |

</details>

## Tools
### PID Tuning
PID (Proportional-Integral-Derivative) calibration for a heater is the processof tuning the three control parameters to achieve optimal temperature regulation. The proportional term (P) controls the heater output based on the current temperature error, providing immediate correction but potentially leading to steady-state error. The integral term (I) accumulates past errors to eliminate steady-state deviation, but excessive tuning can cause overshoot and instability. The derivative term (D) anticipates future errors by reacting to the rate of temperature change, helping to dampen oscillations but making the system sensitive to noise. Proper calibration balances these three terms to ensure fast response, minimal overshoot, and stable temperature control.

<details>
<summary>Screenshot</summary>

![](https://github.com/DigitalArtifex/Flo/blob/main/data/screenshots/extruder_pid.png)

</details>

# Bed Controls
![](https://github.com/DigitalArtifex/Flo/blob/main/data/screenshots/bed_control.png)

## Bed Mesh Viewer
![](https://github.com/DigitalArtifex/Flo/blob/main/data/screenshots/bed_mesh_viewer.png)

## PID Tuning
![](https://github.com/DigitalArtifex/Flo/blob/main/data/screenshots/extruder_pid.png)

# Toolhead Controls
There are two widgets provided on the `Printer Page` that allows you to control the positioning of the toolhead. 

| Toolhead Control Widget | Absolute Position Widget |
|-------------------------|--------------------------|
| ![](https://github.com/DigitalArtifex/Flo/blob/main/data/screenshots/wiki/toolhead/control.png) | ![](https://github.com/DigitalArtifex/Flo/blob/main/data/screenshots/wiki/toolhead/absolute.png) |
| The Toolhead Control Widget provides a CNC-like control for toolhead positioning. It will move the toolhead in the requested direction by the amount specified in the distance selector at the bottom of the widget. The distance selector has `1/5/10/100 mm` selections built in, but the amount can be edited as required. | The Absolute Position Widget provides precise control over the exact coordinates that are required. |

# File Browser

# Printer Tools

# Klipper Terminal

# Printer Settings