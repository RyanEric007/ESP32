# ESP32 workbench

MicroPython projects for the Arduino Nano ESP32 and Lonely Binary ESP32-S3. Start with the dashboard to see how a microcontroller can serve its own browser interface.

| Project | Hardware | What it does |
| --- | --- | --- |
| [PinPulse dashboard](LonelyBinary/ESP32-Dashboard/README.md) | Lonely Binary ESP32-S3 | Displays memory, uptime and GPIO state. Controls outputs and the onboard RGB LED from a browser. |
| [Presence radar](Arduino/mmWaveScanner/main.py) | Arduino Nano ESP32 and HLK-LD2410 | Reads a millimeter-wave presence sensor over UART. The source begins with the wiring map. |
| [Sentinel](Arduino/Sentinel/README.md) | Arduino Nano ESP32 | Serves a local dashboard with a fallback access point when the configured Wi-Fi connection fails. |

## Read the dashboard code

The [startup script](LonelyBinary/ESP32-Dashboard/boot.py), [application](LonelyBinary/ESP32-Dashboard/main.py) and [browser interface](LonelyBinary/ESP32-Dashboard/index.html) run from the same board. Check your board's GPIO numbering before connecting peripherals.

## Before connecting to Wi-Fi

Treat the checked-in settings as public examples. For [Sentinel](Arduino/Sentinel/README.md) and the [mmWave scanner](Arduino/mmWaveScanner/), make a separate copy of `secret.py` outside the checkout. Set your network credentials and choose a unique fallback access point password before copying the file to the board.

The [ESP32 Dashboard](LonelyBinary/ESP32-Dashboard/README.md) uses `secrets.py` (plural). Keep the populated file off GitHub. Check the staged diff before committing changes.
