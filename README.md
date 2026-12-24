# changhong-newtek-ac

ESPHome external component for split air conditioners built by **Changhong** and sold under various brands. It talks to the indoor unit (IDU) over its internal UART protocol and gives you local control in Home Assistant, without the Tuya / Smart Life cloud and without the original Wi-Fi dongle.

This is a fork of [alexpril83/changhong-newtek-ac](https://github.com/alexpril83/changhong-newtek-ac), who reverse-engineered the protocol and wrote the component. The original documentation is in Russian.

## Changes in this fork

- Builds with current ESPHome versions: replaced `format_hex_pretty()`, which broke the build at log level `DEBUG`, and `check_uart_settings()`, which ESPHome removes in 2027.3.0.
- UART settings are now checked when the configuration is validated, not at runtime.
- README and example configuration in English.

**Requires ESPHome 2026.1.0 or newer.**

## Tested devices

| Air conditioner | Hardware | Status |
| :--- | :--- | :--- |
| Newtek 65C12 | ESP8266 | Tested by the original author |
| VISYON X-Future 12000 BTU | SMLIGHT SLWF-01PRO (ESP8266) | Reading the status works, control not tested yet |

According to the original author, it should also work with compatible models from Changhong, DEXP, Biryusa, Rovex and other OEM units that use the 22-byte protocol (`0xAA 0x14 ...`).

A hint that your unit may be compatible: the original dongle shows up in the Tuya developer platform as product `长虹双模通用WiFi模块` (Changhong universal dual-mode Wi-Fi module).

## Features

- **Modes:** `Off`, `Heat/Cool` (auto), `Cool`, `Heat`, `Dry`, `Fan Only`
- **Fan speeds:** `Auto`, `Low`, `Medium`, `High`
- **Swing:** vertical, horizontal or both
- **Presets:** `Boost` (turbo), `Sleep`, `Comfort` (quiet)
- **Room temperature** from the sensor in the indoor unit
- **Display light** as a separate switch
- **Error code** as a diagnostic sensor (`0` = OK, `2` = `F6`, `27` = `E1`, ...)
- **Random session ID** on every start of the ESP

### Known limitation

The horizontal swing state is not read back from the unit. If you change it with the IR remote, Home Assistant does not notice.

## Activating the UART port

On many Changhong / Newtek boards the UART port for the Wi-Fi module is **disabled by default** and the line stays silent. To wake it up, power on the air conditioner and press the **`Display`** button (or `Light` / `LED`) on the original IR remote **6 times in a row**. This starts the Wi-Fi pairing mode, and the board begins to exchange packets.

## Wiring

> **Warning:** Disconnect the air conditioner from mains power before opening it. Parts of the indoor unit carry mains voltage.

- **UART:** 9600 baud, 8N1
- **Signal levels:** The ESP8266 and ESP32 use **3.3 V** logic. If your AC board uses **5 V**, put a level shifter or a voltage divider in front of the ESP's `RX` pin.
- The port may look like USB-A, but it carries UART signals. Do not connect it to a computer.

### Bare ESP8266

Use the hardware UART0 and disable serial logging (`baud_rate: 0`).

| AC board | ESP8266 |
| :--- | :--- |
| `5V` | `VIN` (or `3V3` through a 3.3 V regulator) |
| `GND` | `GND` |
| `TX` | `GPIO3` (RX) |
| `RX` | `GPIO1` (TX) |

### SMLIGHT SLWF-01PRO

Plug the dongle into the USB-A port of the indoor unit in place of the original one. No soldering needed.

```yaml
uart:
  id: ac_uart
  tx_pin: GPIO12
  rx_pin: GPIO14
  baud_rate: 9600
```

## Installation

Add the component and the climate entity to your ESPHome configuration:

```yaml
external_components:
  - source: github://janknieling/changhong-newtek-ac
    components: [changhong_ac]

climate:
  - platform: changhong_ac
    name: "Climate"
    uart_id: ac_uart
    update_interval: 30s
    display_switch:
      name: "Display"
    error_code:
      name: "Error code"
```

See [`example.yaml`](example.yaml) for a complete configuration.

| Option | Required | Description |
| :--- | :--- | :--- |
| `uart_id` | no | UART bus connected to the AC, needed if you have more than one |
| `update_interval` | no | How often the status is requested, default `30s` |
| `display_switch` | no | Switch for the display light |
| `error_code` | no | Sensor with the numeric error code |

## Troubleshooting

Set `logger: level: DEBUG`. Every packet received from the air conditioner then appears in the log as `RX Pkt`. If there are none:

1. Press `Display` 6 times on the IR remote while the unit is switched on.
2. Swap `tx_pin` and `rx_pin`.
3. Check the baud rate and the signal levels.

## Protocol

Reverse-engineered by the original author. TX means sent by the ESP, RX means received from the air conditioner.

**Status request:** `AA 02 01 AD`

**22-byte packet:**

| Byte | Purpose | Values |
| :--- | :--- | :--- |
| `0` | Header | Always `0xAA` |
| `1` | Length | Always `0x14` (20 more bytes) |
| `2` | Type | `0x02` command from the ESP, `0x01` status from the AC |
| `3` | Power | `0x00` off, `0x01` on |
| `4` | Reserved | `0x00` |
| `5` | Vertical swing | `0x00` on, `0x06` off |
| `6` | Command type | TX: `0x03` change settings, `0x0B` poll. RX: `0x09`, `0x0A` or `0x18` seen |
| `7` | Mode | `0x00` auto, `0x01` cool, `0x02` dry, `0x03` heat, `0x04` fan only |
| `8` | Flags (bitmask) | `0x10` display, `0x08` turbo, `0x04` quiet, `0x01` sleep |
| `9` | Fan speed | `0x00` auto, `0x01` low, `0x02` medium, `0x03` high |
| `10` | Target temperature | `0x10` to `0x20` (16 to 32 °C) |
| `11` | Horizontal swing / room temperature | TX: `0x1C` off, `0x1D` on. RX: room temperature in °C (`0x9E` = sensor disconnected) |
| `12`–`16` | Reserved | `0x00` |
| `17`–`18` | Session ID | Random, generated when the ESP starts |
| `19` | Error code | RX: `0x00` OK, `0x02` = `F6`, `0x1B` = `E1` |
| `20` | Reserved | `0x00` |
| `21` | Checksum | Sum of bytes `0` to `20`, `& 0xFF` |

**Example** from a VISYON X-Future (off, cool, target 21 °C, room 8 °C, display on):

```
AA 14 01 00 00 06 18 01 10 00 15 08 00 00 00 00 00 00 00 00 00 0B
```

## Credits

Protocol analysis and original component: [alexpril83](https://github.com/alexpril83/changhong-newtek-ac)
