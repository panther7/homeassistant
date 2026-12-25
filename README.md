# Home Assistant Blueprints

A small collection of Home Assistant automation blueprints.

## Available blueprints

### Motion - Light

Turns on a light when motion is detected in low illumination and turns it off after motion clears. It uses a helper entity to track whether the automation activated the light.

[![Import the Motion - Light blueprint into your Home Assistant instance](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fpanther7%2Fhomeassistant%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fpir_light.yaml)

### Zigbee2MQTT - Tuya TS0043 3 button remote

Connects a Tuya TS0043 three-button remote through Zigbee2MQTT. It supports single press, double press, and long press actions for all three buttons.

[![Import the Tuya TS0043 blueprint into your Home Assistant instance](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fpanther7%2Fhomeassistant%2Fblob%2Fmain%2Fblueprints%2Fautomation%2FTS0043.yaml)

### SONOFF SNZB-02DR2 Remote Control

Synchronizes an external temperature sensor and optional humidity sensor to a selected remote slot on a SONOFF SNZB-02DR2 connected through ZHA or Zigbee2MQTT. Temperature readings in Fahrenheit or Kelvin are converted to Celsius.

[![Import the SNZB-02DR2 blueprint into your Home Assistant instance](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fpanther7%2Fhomeassistant%2Fblob%2Fmain%2Fblueprints%2Fautomation%2FSNZB-02DR2_remote.yaml)

### SONOFF SNZB-02UL Remote Sources

Synchronizes external temperature, optional humidity, and optional pressure sensors with a SONOFF SNZB-02UL connected through ZHA or Zigbee2MQTT. Remote readings are updated when a source changes or Home Assistant starts. Temperature readings in Fahrenheit or Kelvin are converted to Celsius. Optional additional conditions can limit when readings are sent.

[![Import the SNZB-02UL Remote Sources blueprint into your Home Assistant instance](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fpanther7%2Fhomeassistant%2Fblob%2Fmain%2Fblueprints%2Fautomation%2FSNZB-02UL_remote_sources.yaml)

### SONOFF SNZB-02UL Weather Response

Keeps the weather display of a SONOFF SNZB-02UL in sync with a Home Assistant weather entity. The connection type is detected automatically: ZHA answers the device's `get_current_weather` request, Zigbee2MQTT updates the device's weather select. Optional additional conditions can limit when a response is sent.

[![Import the SNZB-02UL Weather Response blueprint into your Home Assistant instance](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fpanther7%2Fhomeassistant%2Fblob%2Fmain%2Fblueprints%2Fautomation%2FSNZB-02UL_weather_response.yaml)

## Usage

1. Click an import button above.
2. Confirm the blueprint import in Home Assistant.
3. Create an automation from the imported blueprint and configure its inputs.

Blueprint files are stored in [`blueprints/automation`](blueprints/automation).
