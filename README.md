# Zigbee2MQTT: device left the network (Telegram)

Home Assistant blueprint that sends a Telegram message when a device leaves the Zigbee network and lets you open, renew or close pairing with the buttons in the message itself.

[![Import blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fandregoncalvespires%2Fz2m-device_leave%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fandregoncalvespires%2Fz2m_device_leave.yaml)

## Requirements

- Home Assistant 2026.3 or later
- Zigbee2MQTT and the MQTT integration
- Telegram bot integration in *polling* or *webhooks* mode (the buttons do not work in *broadcast* mode)

## Installation

1. Click the button above, or go to **Settings > Automations & scenes > Blueprints > Import blueprint** and paste:

   ```
   https://github.com/andregoncalvespires/z2m-device_leave/blob/main/blueprints/automation/andregoncalvespires/z2m_device_leave.yaml
   ```

   Use the file address, as above. The address of the repository page does not work for importing.

2. Create an automation from the blueprint and fill in the fields.

| Field | Default | Description |
|---|---|---|
| Telegram bot | | Bot that sends the alert |
| Chat ID | | Chat that receives the alert |
| Zigbee2MQTT base topic | `zigbee2mqtt` | Same as `base_topic` in Zigbee2MQTT |
| Network name | `Zigbee` | Name shown in the messages |
| Pairing time | 254 s | How long the network stays open |

More than one network? Create one automation for each, with its own base topic.

## Limitation

The alert depends on the `device_leave` event, sent when a device leaves the network. A dead battery, a power cut or loss of signal normally does not trigger it.
