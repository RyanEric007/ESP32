# ESP32 Workbench

MicroPython projects for the Arduino Nano ESP32 and Lonely Binary ESP32-S3. Start with the dashboard to see how a microcontroller can serve its own browser interface.

| Project | Hardware | What it does |
| --- | --- | --- |
| [PinPulse dashboard](LonelyBinary/ESP32-Dashboard/README.md) | Lonely Binary ESP32-S3 | Displays memory, uptime and GPIO state. Controls outputs and the onboard RGB LED from a browser. |
| [Presence radar](Arduino/mmWaveScanner/main.py) | Arduino Nano ESP32 and HLK-LD2410 | Reads a millimeter-wave presence sensor over UART. The source begins with the wiring map. |
| [Sentinel](Arduino/Sentinel/README.md) | Arduino Nano ESP32 | Serves a local dashboard with a fallback access point when the configured Wi-Fi connection fails. |

## PinPulse startup order

1. [boot.py](LonelyBinary/ESP32-Dashboard/boot.py) handles startup.
2. [main.py](LonelyBinary/ESP32-Dashboard/main.py) runs the application.
3. Open the dashboard in a browser to use the [interface served by the board](LonelyBinary/ESP32-Dashboard/index.html).

Check your board's GPIO numbering before connecting peripherals.

## Before connecting to Wi-Fi

Treat the checked-in settings as public examples. Keep the populated file outside the checkout and check the staged diff before committing.

| Project | Local configuration file |
| --- | --- |
| [PinPulse](LonelyBinary/ESP32-Dashboard/README.md) | `secrets.py` (plural) |
| [Presence radar](Arduino/mmWaveScanner/) | `secret.py` |
| [Sentinel](Arduino/Sentinel/README.md) | `secret.py` |

Set the network credentials and choose a unique fallback access point password for the Arduino projects before copying the configuration to the board.
