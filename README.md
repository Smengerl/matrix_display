# 32×8 LED Matrix Display

[![3D Printing](https://img.shields.io/badge/3D_printing-STL-green)](#)
[![ESPhome](https://img.shields.io/badge/homeassistant-ESPhome-green)](#)
[![License](https://img.shields.io/badge/license-CC%20BY--SA%204.0-blue)](http://creativecommons.org/licenses/by-sa/4.0/)

![32x8 LED matrix displays in different colours](./print/photos/variations.jpg)

This project showcases a 32x8 pixel LED matrix display powered by an ESP32, designed for versatile applications such as clocks or smart home displays. Built on a budget of just $10, it uses 3D-printed parts and standard electronic components. Full source code and resources are provided to help you build it from scratch.

## Table of Contents
- [Mechanics](#mechanics)
- [Electronics](#electronics)
- [Usage](#usage)
- [Acknowledgements](#acknowledgements)
- [Development](#development)
- [License](#license)
- [Authors](#authors)


Example use cases:
| Clock with NTP sync | Solar production panel for home assistant |
| ------------------- | ------------------------------------------------- |
|<img src="./print/photos/example_usage_clock.jpg" alt="example_usage" width=450/>|<img src="./print/photos/example_usage_home_assistant.jpg" alt="example_usage" width=450/>|
| A standalone clock with an LED matrix display that automatically syncs time via NTP.<br><br>- Displays the current time in HH:MM format<br>- Customizable animations and dimming<br>- Automatic time synchronization using NTP | A multi-purpose Home Assistant display for various use cases, such as showing solar production and HEMS state.<br><br>- Home Assistant integration via ESPHome<br>- Displays arbitrary text<br>- Configurable parameters like fonts<br>- Integration with Home Assistant automation |
| [Go to Example](#clock-with-ntp-sync) | [Go to Example](#solar-production-control-panel-for-home-assistant) |


By experimenting with different filament colors, LED panels, and optional acrylic plates (see the photo above), you can create a variety of styles.


## Mechanics

Renderings / Prototype:
| Front                                                | Back                                                 | Isometric |
| ---------------------------------------------------- | ---------------------------------------------------- | --------- |
| <img src="./print/rendering/front.png" alt="front"/> | <img src="./print/rendering/back.png" alt="back"/>   | <img src="./print/rendering/iso.png" alt="iso"/> |
| <img src="./print/photos/front.jpg" alt="front"/> | <img src="./print/photos/back.jpg" alt="back"/>   | <img src="./print/photos/iso.jpg" alt="iso"/> |


The housing consists of a front and back piece, with an optional acrylic plate for a cleaner look (look for the difference in the example photos).

### 3D-Printed Parts

| Filename                     | Thumbnail                                                                | Required | Notes |
| ---------------------------- | -------------------------------------------------------------------------| -------- | ------|
| `./print/stl/frontside.stl`      | <img src="./print/png/frontside.png" alt="frontside" width="300"/> | 1        | |
| `./print/stl/backside.stl`       | <img src="./print/png/backside.png" alt="backside" width="300"/>   | 1        | |

Printer settings:
- Material: PETG
- Recommended orientation: Print the front piece upside down (front facing the print bed) to avoid supports. For a cleaner look, print it reversed with ironing enabled, but note that this requires more support material.
- Use "fuzzy skin" for a nice texture on the outside walls.
- No rafts or brims are required.

### Print time and material

**Slicer settings:** Bambu Studio, printer Bambu Lab H2D 0.4 mm nozzle, process *0.20mm Standard @BBL H2D* (2 walls, 5 top / 3 bottom layers), textured PEI plate, one part per plate. PETG, 15 % grid infill, no supports.

The STL files are already turned into print orientation: load them as they are (the picture shows each part on the bed). Times and weights are slicer estimates, not measured prints.

**Display**

| Part | On the print bed | Qty | Orientation | Time each | Weight each |
| ---- | ---------------- | --- | ----------- | --------- | ----------- |
| `frontside.stl` | <img src="print/png/frontside.png" width="200"/> | 1 | as loaded | 1 h 07 min | 37 g |
| `backside.stl` | <img src="print/png/backside.png" width="200"/> | 1 | as loaded | 1 h 15 min | 30 g |
| **Total** | | | | **2 h 22 min** | **67 g** |

### Required parts

| Name | Spec | Quantity | Notes |
| ---- | ---- | -------- | ----- |
| cylinder head screw | M3×5 mm (e.g. DIN EN ISO 4762) | 4 | ESP32 board into the back |
| cylinder head screw | M3×10 mm (e.g. DIN EN ISO 4762) | 4 | LED matrix into the back |
| cylinder head screw | M3×10 mm (e.g. DIN EN ISO 4762) | 4 | front and back together |
| semi-transparent acrylic board | max 2 mm, 140-150 mm × 33-35 mm | 1 | optional, for a cleaner look |

The screws cut their own thread into the plastic.

**Check your boards before printing** (dimensions in the model):

| Board | Size | Mounting holes (centre to centre) |
| ----- | ---- | --------------------------------- |
| ESP32 dev module | 53 × 29 mm | 47.5 × 23 mm, 3 mm |
| 4 × 8×8 LED matrix (FC16) | 132 × 32 mm | 66.7 × 20 mm |

ESP32 boards differ in size and hole spacing.

Use an ESP32 board **without soldered pin headers**: there are only 7.5 mm between the board and the LED matrix above it, but
usual pin headers stick out about 8.5 mm. Solder the wires directly to the board.

### Assembly

Wire and flash the electronics first (see [Electronics](#electronics) and [Usage](#usage)) and test them on the table.

1. Screw the ESP32 into the back with 4 × M3×5, USB port towards the opening.
2. Screw the LED matrix into the back with 4 × M3×10.
3. Optional: glue the acrylic plate into the front.
4. Put front and back together and tighten them from the back with 4 × M3×10. Tighten gently, the threads are cut into plastic.
5. Secure loose wires with a little hot glue.

![assembly](./print/assembly.gif)


## Electronics

### Part list

| Unit price | Quantity | Partname                   | Example   | Notes |
| ---------- | -------- | -------------------------- | --------- | ----- |
| 5 USD      | 1        | ESP32 Dev module           | <a href="https://de.aliexpress.com/item/1005006474308440.html">AliExpress</a> | USB-C version, without soldered pin headers (see [Required parts](#required-parts)) |
| 3 USD      | 1        | 4 digit 8x8 LED matrix display (MAX7219 FC16) | <a href="https://de.aliexpress.com/item/1005006976020684.html">AliExpress</a> |  |

Total cost: under 10 USD!



### Schematics

![schematics](./schematics/schematics.jpg)

| ESP32 | LED matrix (input side) |
| ----- | ----------------------- |
| 5V | VCC |
| GND | GND |
| GPIO 23 | DIN |
| GPIO 21 | CS |
| GPIO 5 | CLK |

The code in this repository and the ESPHome configuration use the same pins.



## Usage

The display can be used for various applications. Below are some examples:

### Clock with NTP sync

A simple standalone application that syncs time via NTP and displays it on the LED matrix

#### Prerequisites

- PlatformIO
- MD_Parola (via PIO)
- ESPDateTime (via PIO) 
- WiFiManager (via PIO)

#### Installation

1. Clone the repository:
   ```sh
   git clone https://github.com/Smengerl/matrix_display.git
   ```
2. Open the project in PlatformIO.
3. Wait for PlatformIO to download the required libraries.
4. Compile and upload the project to your ESP32.

#### Usage
- Power on the ESP32.
- On first use, connect to the ESP32's access point and configure your WiFi credentials.
- Wait for NTP synchronization.
- The current time will be displayed on the LED matrix.






### Generic home assistant display

This example integrates the display with Home Assistant using ESPHome.

#### Prerequisites

- Home Assistant
- ESPHome
- [ESPTimeCast](https://github.com/mfactory-osaka/ESPTimeCast) – ready-made firmware for this kind of display, if you prefer it over the code in this repository

#### Installation

1. Register the ESP32 with ESPHome (e.g., via ESPHome Web).
2. Rename the device to matrix-display (so that `matrix-display.yaml` is the .yaml of your ESP home configuration for the device)
3. Copy the contents of [./ha_scripts](././ha_scripts) to the folder `[homeassistant]/config/esphome`, replacing `matrix-display.yaml`
   - The config reads `wifi_ssid`, `wifi_password`, `matrix_display_api_key`, `matrix_display_ota_pw` and `matrix_display_fallback_pw` from `secrets.yaml`. Copy [`ha_scripts/secrets.yaml.example`](./ha_scripts/secrets.yaml.example) to `[homeassistant]/config/esphome/secrets.yaml` and fill in your own values (`secrets.yaml` is git-ignored).
4. Download the desired fonts and place them in the fonts subfolder. Fonts can be found at [1001fonts.com](https://www.1001fonts.com/pixel-fonts.html). Due to unclear licenses, I'm not sharing them here but you should not have any issue finding them by the name in the code on that page. If you want other fonts, you should have no issues adapting the code as all is in fonts.yaml and font_helper.h.
5. Customize `fonts.yaml` if needed, e.g. if you want to use further material-design icons than the one I had added as an example 
6. Open `matrix-display.yaml` in ESPHome and upload the configuration to the device.
7. Once installed, the device will appear in Home Assistant. Set up the device giving it a name (in the following I assume you called it again matrix_display) and you are ready to go. 


#### Usage


The device will show up in Home Assistant under the ESPHome integration.
<img src="./homeassistant_device_control_panel.jpg" alt="control_panel"/>


Use automations to update the display text based on events. For example, the following automation updates the display every minute:

```yaml
alias: Clock
description: ""
triggers:
  - trigger: time_pattern
    seconds: "0"
  - type: connected
    device_id: [YOUR DEVICE ID]
    entity_id: [YOUR ENTITY ID]
    domain: binary_sensor
    trigger: device
conditions: []
actions:
  - action: text.set_value
    metadata: {}
    data:
      value: "{{now().strftime('%H:%M')}}"
    target:
      entity_id: text.matrix_display_text_input
mode: single
```




### Solar production control panel for home assistant

This example displays solar production data and the state of your home energy management system (HEMS).

Features:
- Displays battery state of charge (SOC) as an icon.
- Shows whether energy is being imported or exported to the grid.
- Displays current solar production in kW.

```yaml
alias: Display solar production
description: ""
triggers:
  - entity_id: sensor.inverter_input_power
    trigger: state
  - entity_id: sensor.battery_state_of_capacity
    trigger: state
  - entity_id: sensor.power_meter_active_power
    trigger: state
  - type: connected
    device_id: [YOUR DEVICE ID]
    entity_id: [YOUR ENTITY ID]
    domain: binary_sensor
    trigger: device
conditions: []
actions:
  - variables:
      power_kw: >-
        {{ (states('sensor.inverter_input_power') | float(0) / 1000) | round(1)
        }}
      power_kw_s: |-
        {% if power_kw >= 1 %}
          {{ power_kw | round(1) | string }}k
        {% elif power_kw > 0 %}
          {{ power_kw | string | replace("0.", ".") }}k
        {% else %}
          -k
        {% endif %}
      active_power: "{{ states('sensor.power_meter_active_power') | int(0) }}"
      battery_level: "{{ states('sensor.battery_state_of_capacity') | int(0) }}"
      battery_power: "{{ states('sensor.battery_charge_discharge_power') | float(0) }}"
      mdi_icon: |-

        {% if active_power > 50 %}
          {{ "\U000F0F9C" }}
          {# mdi:home-import-outline (exporting to grid) #}

        {% elif active_power < -50 %}
          {{ "\U000F0D3E" }}
          {# mdi:import (importing from grid) #}

        {% else %}

          {% if battery_power > 0 %}
            {% if battery_level < 10 %}
              {{ "\U000F089F" }}
            {% elif battery_level < 20 %}
              {{ "\U000F089C" }}
            {% elif battery_level < 30 %}
              {{ "\U000F0086" }}
            {% elif battery_level < 40 %}
              {{ "\U000F0087" }}
            {% elif battery_level < 50 %}
              {{ "\U000F0088" }}
            {% elif battery_level < 60 %}
              {{ "\U000F089D" }}
            {% elif battery_level < 70 %}
              {{ "\U000F0089" }}
            {% elif battery_level < 80 %}
              {{ "\U000F089E" }}
            {% elif battery_level < 90 %}
              {{ "\U000F008A" }}
            {% elif battery_level < 100 %}
              {{ "\U000F008B" }}
            {% else %}
              {{ "\U000F0085" }}
            {% endif %}


          
          {% else %}

            {% if battery_level < 10 %}
              {{ "\U000F008E" }}
            {% elif battery_level < 20 %}
              {{ "\U000F007A" }}
            {% elif battery_level < 30 %}
              {{ "\U000F007B" }}
            {% elif battery_level < 40 %}
              {{ "\U000F007C" }}
            {% elif battery_level < 50 %}
              {{ "\U000F007D" }}
            {% elif battery_level < 60 %}
              {{ "\U000F007E" }}
            {% elif battery_level < 70 %}
              {{ "\U000F007F" }}
            {% elif battery_level < 80 %}
              {{ "\U000F0080" }}
            {% elif battery_level < 90 %}
              {{ "\U000F0081" }}
            {% elif battery_level < 100 %}
              {{ "\U000F0082" }}
            {% else %}
              {{ "\U000F0079" }}
            {% endif %}


          {% endif %}

        {% endif %}
  - if:
      - condition: template
        value_template: "{{ active_power > 50 }}"
    then:
      - action: text.set_value
        metadata: {}
        data:
          value: "{{ mdi_icon }} {{ power_kw_s }}"
        target:
          entity_id: text.matrix_display_text_input
    else:
      - action: text.set_value
        metadata: {}
        data:
          value: "{{ mdi_icon }} {{ power_kw_s }}"
        target:
          entity_id: text.matrix_display_text_input
mode: single
```




## Acknowledgements
- MD_Parola library by MajicDesigns
- home assistant
- ESP home



## Development

Contributions are welcome.  
See `CONTRIBUTING.md` for details and follow the `CODE_OF_CONDUCT.md` when contributing.

All .stl, .png, and assembly pictures are automatically exported via my Fusion add-in, see [here](https://github.com/smengerl/fusion-exporter)

## License

This project is licensed under the Creative Commons Attribution-ShareAlike 4.0 International License (CC BY-SA 4.0) — see `LICENSE.txt` for details or visit http://creativecommons.org/licenses/by-sa/4.0/

## Authors

- Simon Gerlach <https://github.com/Smengerl>

---

If something in this README is missing or unclear, please open an issue in the repository so the instructions can be improved.
