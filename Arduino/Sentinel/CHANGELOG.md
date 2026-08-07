# RyancitoSentinal v4

## v4.9.2 AP/BLE radio coexistence

- Replaced the 100%-duty active BLE scan with a 33%-duty passive scan while
  the collector is serving its fallback AP.
- Preserved the original full active BLE scan in station/home-network mode.
- Centralized BLE scan startup so the same mode-specific parameters are used
  after Wi-Fi surveys and initial startup.
- Added the AP-mode BLE parameters to diagnostics and documented the tradeoff
  that scan-response-only names may be unavailable in fallback mode.

## v4.9.1 AP association compatibility

- Removed optional `channel` and `max_clients` AP configuration parameters.
- The fallback AP now uses only the SSID, WPA2 mode, and key combination that
  was verified to associate successfully on Nano ESP32 MicroPython v1.28.
- Kept the HTTP socket backlog separate from Wi-Fi client configuration.

## v4.9 secured AP and Nano ESP32 tuning

- Restored a WPA2 fallback AP using `AP_SSID` and `AP_PASSWORD` exclusively
  from `secret.py`; passwords are validated as 8-63 characters.
- Kept the Nano ESP32 MicroPython v1.28-compatible order of activating AP mode
  before applying `security`, `key`, channel, and client-limit settings.
- Limited failed station retries so they do not continue behind fallback AP
  mode, selected stable AP channel 6, and limited the collector to two clients.
- Increased static-file chunks to 2 KB and drains BLE ingress between chunks
  to improve dashboard loading without starving evidence processing.
- Full API batches now trigger an immediate follow-up poll, improving recovery
  after brief phone disconnections.
- Avoided redundant PWM writes when the proximity LED color is unchanged.
- Confirmed Nano ESP32 GPIO48 and GPIO46/0/45 LED mappings against the Arduino
  pinout and kept bounded rings appropriate to ESP32-S3 memory/radio sharing.
- Bumped firmware and browser asset versions to 4.9.

## v4.8 manual OUI import

- Removed automatic `/oui.csv` loading and the collector route that served it
  because transferring the large database delayed dashboard loading.
- Restored manual browser import as the only OUI workflow; imported records
  remain persistent in that browser's IndexedDB.
- Updated dashboard cache versions and OUI instructions.

## v4.7.2 Nano ESP32 MicroPython v1.28 AP startup

- Fixed `OSError: Wifi Invalid Mode` by activating the AP interface before
  setting its SSID, as required by the Nano ESP32 MicroPython v1.28 build.
- The fallback AP remains open because no key or security setting is applied.

## v4.7.1 open AP compatibility

- Fixed fallback AP startup on Nano ESP32 MicroPython builds that do not
  accept the `AUTH_OPEN`, `authmode`, or `security` compatibility names.
- The open AP now uses the documented sequence: configure `ssid`, then
  activate the interface.
- Added a REPL message confirming the open AP name and IP address.

## v4.7 network setup and status polish

- Changed the fallback access point to an intentionally open, passwordless
  network.
- Made `secret.py` the only source for station SSID and password and removed
  legacy `HOME_*` aliases and embedded credential fallbacks.
- Balanced the three Status columns with equal widths, matching metric rows,
  aligned content, and subtle cyan separators while retaining the dark
  cyan/purple theme.
- Added automatic first-use import of `/oui.csv` into browser IndexedDB when
  the file is installed on the collector; manual browser import remains
  available as a fallback.
- Updated setup and security documentation for the new network and OUI flows.

## v4.6 BLE forensic analysis

- Added the official IEEE MA-L OUI CSV link and import instructions to the
  built-in Help guide.
- Added decoded-field and raw-byte diffs for the latest distinct BLE
  advertisements.
- Added distinct-payload history with occurrence counts and time windows.
- Added minimum, maximum, average, median, and signal-volatility statistics.
- Added an observation-gap presence timeline with an explicit evidentiary
  limitation.
- Added persistent bookmarks for specific advertisement changes; bookmark
  details remain analyst-derived annotations and are exported with evidence.

## v4.5 manufacturer identification

- Added browser-side decoding for common Bluetooth SIG company identifiers.
- Added persistent import and clearing of IEEE MA-L or simple OUI/vendor CSV
  databases for WiFi BSSID lookup.
- Added manufacturer source and confidence language to BLE and WiFi detail
  cards.
- Added derived manufacturer information to JSON and CSV evidence exports.
- Locally administered WiFi addresses are explicitly identified as unsuitable
  for OUI vendor lookup.

## v4.4 status and filter ordering

- Status now presents Client before Connection (`Mac · Live · latency`).
- BLE signal filters are ordered nearest to farthest.

## v4.3 dashboard flow

- Positioned Explainable Insights directly below Status and above both radio
  sections to make clear that it summarizes BLE and WiFi.
- Made every insight open its related BLE or WiFi detail card.
- Replaced the separate Show All and Show Ignored controls with Clear Filters.
- Combined connection state and browser client into one aligned Status field.
- Standardized visible dashboard wording to WiFi and removed redundant
  “Nearby” labels.

## v4.2 evidence clear and signal filters

- Clear Browser Evidence now reloads the dashboard after IndexedDB deletion
  and creates exactly one clean replacement session.
- The BLE color legend is now a set of persistent display-filter buttons.
- Signal-band filters never remove raw observations from storage or exports.
- Print reports include only enabled signal-band labels and retain their solid
  colors.

## v4.1 session reset correction

- New Session and Clear Browser Evidence now reset both BLE and Wi-Fi DOM
  tables, counters, trends, annotations, insights, open detail state, and
  session-library state.
- Added explicit progress/success/failure feedback.
- IndexedDB deletion now reports when another open dashboard tab blocks it.

## Evidence workflow

- Added Session Library with review, rename, comparison, historical export,
  selective deletion, and explicit session closing.
- Added JSON import and SHA-256 verification.
- Added evidence schema version and documented hash procedure.
- Added ESP32 monotonic time, browser receipt time, estimated wall-clock time,
  timestamp source, and timing uncertainty to BLE observations.
- Added per-device analyst annotations, classifications, tags, and watchlists.
- Added browser storage usage and optional session retention.

## Analysis

- Added explainable insights for new and strong BLE identifiers, changed BLE
  advertisements, watchlist observations, open Wi-Fi, duplicate SSIDs, and
  Wi-Fi channel/security changes.
- Added timeline previews and two-session identifier comparisons.
- Expanded BLE decoding for 32-bit and 128-bit service UUIDs, service data,
  TX power, and Appearance.
- Replaced distance and movement claims with signal bands and signal trends.
- Renamed sightings to recorded observations.

## Reliability and security

- Rate-limited forced Wi-Fi scans to one every five seconds.
- Added raw-ring high-water mark and HTTP request count diagnostics.
- Fallback AP mode no longer becomes open when a configured password is too
  short; it uses the documented secure fallback password instead.
- Preserved fixed-size ESP32 rings, browser-side aggregation, and bounded
  device tracking.
