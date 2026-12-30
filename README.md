# ESP32 workbench

My ESP32 learning log, from Arduino sketches to a dashboard for the Lonely Binary board.

## Explore the projects

| Project | Folder |
| --- | --- |
| ESP32 Dashboard | [LonelyBinary / ESP32-Dashboard](LonelyBinary/ESP32-Dashboard) |
| Millimeter-wave scanner | [Arduino / mmWaveScanner](Arduino/mmWaveScanner) |
| Sentinel | [Arduino / Sentinel](Arduino/Sentinel) |

Before flashing a project, check the board selection and pin assignments against your hardware. GPIO numbers can differ between ESP32 boards.

## Before connecting to Wi-Fi

Treat the checked-in settings as public examples. For [Sentinel](Arduino/Sentinel/README.md) and the [mmWave scanner](Arduino/mmWaveScanner/), make a separate copy of `secret.py` outside the checkout. Set your network credentials and choose a unique fallback access point password before copying the file to the board.

The [ESP32 Dashboard](LonelyBinary/ESP32-Dashboard/README.md) uses `secrets.py` (plural). Keep the populated file off GitHub. Check the staged diff before committing changes.
