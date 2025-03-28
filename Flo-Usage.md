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

| Settings |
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

## UI Elements
<details>
<summary>Temperature Graph</summary>

| Temperature Graph |
|-------------------|
| ![](https://github.com/DigitalArtifex/Flo/blob/main/data/screenshots/wiki/extruder/temperature.png) |
| <p>Shows the current temperature of the extruder over time</p> |

</details>

<details>
<summary>Bed Settings</summary>

| Settings |
|:-------------------:|
| ![](https://github.com/DigitalArtifex/Flo/blob/main/data/screenshots/wiki/bed/settings.png) |
| <p>Allows you to set the temperature of the print bed |

</details>

<details>
<summary>Bed Tools</summary>

| Tool Selector     |
|-------------------|
| ![](https://github.com/DigitalArtifex/Flo/blob/main/data/screenshots/wiki/bed/tools.png) |
| <p>Commonly used bed functions. Tools are covered individually in the Bed Tools Section</p> |

</details>

<details>
<summary>Bed Health</summary>

| Health |
|:-------------------:|
| ![](https://github.com/DigitalArtifex/Flo/blob/main/data/screenshots/wiki/bed/health.png) |
| Shows the calculated health details of the bed mesh. Mesh health is calculated as $health=(1-\frac{variance}{0.5})*100$ where `variance` is the distance between the highest and lowest probe points. This means a mesh result with a variance of 0.5 or higher will have 0% bed health, and printing without bed leveling is not recommended until it is fixed |

</details>
<details>
<summary>Adjustment Screws</summary>

| Screws |
|:-------------------:|
| ![](https://github.com/DigitalArtifex/Flo/blob/main/data/screenshots/wiki/bed/screws.png) |
| Displays the suggested adjustment amount and direction of the bed screws. `Calibrate Adjustment Screws` must be run for this data to populate |

</details>
<details>
<summary>Status Gauges</summary>

| Status Gauges |
|:-------------------:|
| ![](https://github.com/DigitalArtifex/Flo/blob/main/data/screenshots/wiki/bed/gauges.png) |
| <p>Shows the current temperature, power state and health of the print bed</p> |

</details>

## Tools
### PID Tuning
PID (Proportional-Integral-Derivative) calibration for a heater is the processof tuning the three control parameters to achieve optimal temperature regulation. The proportional term (P) controls the heater output based on the current temperature error, providing immediate correction but potentially leading to steady-state error. The integral term (I) accumulates past errors to eliminate steady-state deviation, but excessive tuning can cause overshoot and instability. The derivative term (D) anticipates future errors by reacting to the rate of temperature change, helping to dampen oscillations but making the system sensitive to noise. Proper calibration balances these three terms to ensure fast response, minimal overshoot, and stable temperature control.

<details>
<summary>Screenshot</summary>

![](https://github.com/DigitalArtifex/Flo/blob/main/data/screenshots/extruder_pid.png)

</details>

### Bed Mesh Viewer
The `Bed Mesh Viewer` contains the information related to the bed mesh including adjustment screws, raw probe data, mesh health and an interactive mesh visualizer.

<details>
<summary>Screenshot</summary>

![](https://github.com/DigitalArtifex/Flo/blob/main/data/screenshots/bed_mesh_viewer.png)

</details>

#### UI Elements


<details>
<summary>Bed Health</summary>

| Health |
|:-------------------:|
| ![](https://github.com/DigitalArtifex/Flo/blob/main/data/screenshots/wiki/bed/health.png) |
| Shows the calculated health details of the bed mesh. Mesh health is calculated as $health=(1-\frac{variance}{0.3})*100$ where `variance` is the distance between the highest and lowest probe points. This means a mesh result with a variance of 0.3 or higher will have 0% bed health, and printing without bed leveling is not recommended until it is fixed |

</details>
<details>
<summary>Adjustment Screws</summary>

| Screws |
|:-------------------:|
| ![](https://github.com/DigitalArtifex/Flo/blob/main/data/screenshots/wiki/bed/screws.png) |
| Displays the suggested adjustment amount and direction of the bed screws. `Calibrate Adjustment Screws` must be run for this data to populate |

</details>
<details>
<summary>Probed Data</summary>

| Probed Data |
|:-------------------:|
| ![](https://github.com/DigitalArtifex/Flo/blob/main/data/screenshots/wiki/bed/probed.png) |
| Displays the actual probe data for each of the configured probed points |

</details>
<details>
<summary>Mesh Viewer</summary>

| Mesh Viewer |
|:-------------------:|
| ![](https://github.com/DigitalArtifex/Flo/blob/main/data/screenshots/wiki/bed/viewer.png) |
| Displays the calculated mesh data in a 3D Graph.  |

</details>

# Toolhead Controls
There are two widgets provided on the `Printer Page` that allows you to control the positioning of the toolhead. 

<details>
<summary> Toolhead Control Widget </summary>

| Toolhead Control Widget |
|:-------------------------:|
| ![](https://github.com/DigitalArtifex/Flo/blob/main/data/screenshots/wiki/toolhead/control.png) |
| The Toolhead Control Widget provides a CNC-like control for toolhead positioning. It will move the toolhead in the requested direction by the amount specified in the distance selector at the bottom of the widget. The distance selector has `1/5/10/100 mm` selections built in, but the amount can be edited as required. |

</details>

<details>
<summary>Absolute Position Widget</summary>

| Absolute Position Widget |
|:-------------------------:|
| ![](https://github.com/DigitalArtifex/Flo/blob/main/data/screenshots/wiki/toolhead/absolute.png) |
| The Absolute Position Widget provides precise control over the exact coordinates that are required. |

</details>

# File Browser
![](https://github.com/DigitalArtifex/Flo/blob/main/data/screenshots/file_browser.png)

The file browser provides a way to manage the GCode files exposed by the Klipper instance. You can create and delete folders and upload, delete and edit GCode Files.

<details>
<summary>File Preview</summary>

![](https://github.com/DigitalArtifex/Flo/blob/main/data/screenshots/file_preview.png)

</details>

# Printer Tools
![](https://github.com/DigitalArtifex/Flo/blob/main/data/screenshots/printer_tools.png)
The `Printer Tools Dialog` provides a set of tools and wizards for common setup steps.

* Generic Heater PID Tuning
* Z-Offset Wizard
* Input Shaper Wizard 

# Klipper Terminal
![](https://github.com/DigitalArtifex/Flo/blob/main/data/screenshots/klipper_terminal.png)
The `Printer Terminal Page` provides a way to issue GCode and Klipper commands where messages and responses are mostly grouped. It is also designed to recognize incorrect formatting and missing parameters of supported Klipper commands

# Printer Settings
![](https://github.com/DigitalArtifex/Flo/blob/main/data/screenshots/printer_settings.png)
The printer settings page gives an overview of the current system metrics from CPU/MCU usage to file system and network usage. It also provides a means of modifying configurations, updating system packages, managing user access and controlling the run state of system services.

<details>
<summary>Power Options</summary>

| Power Options |
|:------------------------:|
| ![](https://github.com/DigitalArtifex/Flo/blob/main/data/screenshots/power_options.png) |
| Power Options allow you to perform either a `Machine Shutdown`, `Machine Reboot`, `Firmware Restart` or a `Klipper Restart` |

</details>

<details>
<summary>File Editor</summary>

| File Editor |
|:------------------------:|
| ![](https://github.com/DigitalArtifex/Flo/blob/main/data/screenshots/file_editor.png) |
| The File Editor also allows you to edit and save printer configuration files |

</details>