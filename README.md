# BrauNode — Distributed ESP32-S3 Brewery Automation Ecosystem

**BrauNode** is a modular, offline-resilient, ESP32-S3 brewery automation platform built on **ESPHome** and **LVGL**. It covers the entire brewing lifecycle—from raw ingredient inventory and hot-side mashing/boiling to fermentation, BLE hydrometer bridging, kegerator tap tracking, and centralized network monitoring.

Every node operates independently with local flash persistence and web dashboards, while automatically discovering sibling nodes on the local network via **mDNS** (`_braunode-*._tcp`) and exchanging lightweight **HTTP JSON** handoffs.

---

## Ecosystem Architecture

                       ┌──────────────────────┐
                       │   BrauNode Vault     │
                       │  Cellar & Stock ERP  │
                       └────▲──────┬─────▲────┘
       1. Deduct Grain/Hops │      │     │ 4. Deposit Kegs/Bottles
          (/api/deduct)     │      │     │    (/api/deposit)
                            │      │     │
┌────────────────────┐      │      │     │      ┌────────────────────┐
│   BrauNode Brew    ├──────┘      │     └──────┤   BrauNode Ferm    │
│ Mash & Boil Ctrl   ├─────────────┼────────────► Fermentation Ctrl  │
└─────────┬──────────┘  2. Batch   │            └─────────▲──────────┘
          │               Handoff  │                      │
          │            (/brew_handoff)                    │ 3. Telemetry
          │                        │                      │    (/ispindel)
          │                        │            ┌─────────┴──────────┐
          │                        │            │  BrauNode Bridge   │
          │                        │            │ Tilt & RAPT Pill   │
          │                        │            └────────────────────┘
          │                        │ 5. Pull Keg
          │                        ▼    (/api/withdraw)
          │            ┌────────────────────┐
          │            │   BrauNode Tap     │
          │            │  6-Tap Kegerator   │
          │            └─────────┬──────────┘
          │                      │
          ▼                      ▼
  ┌──────────────────────────────────────────────┐
  │               BrauNode Dash                  │
  │  mDNS Auto-Discovery & Command Center (/dash)│
  └──────────────────────────────────────────────┘

### Module Overview

| Node | Hardware Target | Primary Role | Local Web UI | mDNS Service |
| :--- | :--- | :--- | :--- | :--- |
| **BrauNode Brew** | Waveshare ESP32-S3-Touch-LCD-7 (`800×480`) | Universal AIO & Braumeister mash/boil PID controller, BeerXML importer | `/brewcontrol` | `_braunode-brew._tcp` |
| **BrauNode Ferm** | Waveshare ESP32-S3-Touch-LCD-7 (`480×800` Portrait) | 4-stage fermentation controller with iSpindel & DS18B20 dual-sensor failover | `/fermcontrol` | `_braunode-ferm._tcp` |
| **BrauNode Tap** | Waveshare ESP32-S3-Touch-LCD-7 (`800×480`) | Kegerator thermostat + 6-channel NAU7802 load-cell taplist | `/tapcontrol` | `_braunode-tap._tcp` |
| **BrauNode Vault** | ESP32-S3-DevKitC-1 (`N16R8`, Headless) | Inventory database (40 finished beer slots, 24 malts, 24 hops, 20 yeast/misc) | `/vault` | `_braunode-vault._tcp` |
| **BrauNode Bridge** | ESP32-S3-DevKitC-1 (`N16R8`, Headless) | Passive BLE-to-Wi-Fi gateway for **Tilt** & **RAPT Pill** hydrometers | `/bridge` | `_braunode-bridge._tcp` |
| **BrauNode Dash** | ESP32-S3-DevKitC-1 (`N16R8`, Headless) | Centralized brewery command center aggregating live telemetry from all nodes | `/dash` | `_braunode-dash._tcp` |
---

## Key Features

### 1. BrauNode Brew (Hot-Side Controller)
* **Universal Kettle Presets + Custom Tuning:** Built-in profiles for **BM10 (1.0/1.2kW)**, **BM20 (2.0kW)**, **BM50 1-Pump (3.3kW)**, **BM50 2-Pump (3.3kW)**, **Small AIO 30–40L (2.5kW)** (BrewZilla 35L, Grainfather G30, Brew Monk, Vevor), and **Big AIO ~65L (3.5kW)**, plus independent `EL 1` / `EL 2` wattage tuning (`100W` steps).
* **230V Breaker Load Management:** Caps total duty cycle or alternates dual elements every 10s to stay safely under `10A`, `13A`, or `16A` household fuses.
* **Mash-In Confirmation & Boilover Protection:** Holds strike temperature until the brewer confirms grain-in; throttles heater output during the hot break (`96°C+` for the first 3 minutes) to a configurable soft-boil cap (default `75%`) with sudden foam-spike cutoff.
* **BeerXML Importer & Vault Integration:** Browser-based BeerXML parser extracts mash steps, boil time, hop additions, fermentation stages, and raw ingredients (`FERMENTABLE`, `HOP`, `YEAST`) for one-tap stock deduction from **BrauNode Vault**.

### 2. BrauNode Ferm (Cold-Side Controller)
* **Multi-Stage Profiles:** Up to 4 programmable temperature/day stages with automatic progression and indefinite cold-crash/final temperature hold.
* **Dual-Sensor Control:** Uses **iSpindel** or **BrauNode Bridge** (`/ispindel` HTTP JSON) as primary control with automatic timeout fallback to a wired DS18B20 thermowell probe.
* **Safety & Compressor Guards:** Configurable hysteresis deadband, compressor short-cycle minimum off-time (`comp_min_off_min`), over-temp cutoff (`>35.5°C`), dry-fire spike detection, and detached-probe runaway protection.

### 3. BrauNode Tap (Kegerator & Digital Taplist)
* **6-Tap Load-Cell Telemetry:** Reads 6 independent **NAU7802** 24-bit ADCs via a **TCA9548A** I2C multiplexer (`0x70`), calculating density-compensated remaining liters using each beer's actual Final Gravity (`FG`) and empty keg tare weight.
* **Dynamic 2–6 Tap Grid:** Automatically scales LVGL tap cards and color-coded level bars (`>35%` green, `15–35%` amber, `<15%` red) for 2 to 6 active lines.
* **Vault & Ferm Integration:** Receives freshly kegged batches directly from **Ferm** (`/ferm_handoff`) or browses and withdraws cellar kegs from **Vault** (`GET /api/kegs` -> `POST /api/withdraw`).

### 4. BrauNode Vault, Bridge & Dash (Headless Infrastructure)
* **Vault:** Flash-backed inventory manager supporting manual restocking, batch deposits from **Ferm**, keg withdrawals to **Tap**, and ingredient deductions from **Brew**.
* **Bridge:** Passively decodes **Tilt** iBeacon frames (Company ID `0x004C`, all 8 colors) and **KegLand RAPT Pill** BLE advertisements (Company ID `0x4B4C`, v1/v2), routing each hydrometer independently to one or more **BrauNode Ferm** controllers.
* **Dash:** Auto-discovers all `_braunode-*._tcp` services via mDNS, polls `/api/status` round-robin every 2 seconds, and serves a responsive command center at `/dash`.
---

## Hardware & Wiring Pinouts

### Display Nodes (`Brew`, `Ferm`, `Tap`)
All three touchscreen nodes share the **Waveshare ESP32-S3-Touch-LCD-7 (`800×480`)** carrier board paired with an external **PCF8574** I2C GPIO expander (`0x20`) for SSRs/relays and a **DS18B20** 1-Wire bus.

#### Shared Core Pins (Waveshare 7" ESP32-S3)

| Interface / Function | ESP32-S3 Pin | Notes |
| :--- | :--- | :--- |
| **I2C SDA** | `GPIO8` | Shared bus (`CH422G`, `GT911`, `PCF8574`, `TCA9548A`) |
| **I2C SCL** | `GPIO9` | `400kHz` on Tap, standard on Brew/Ferm |
| **1-Wire Temp Bus** | `GPIO6` | `DS18B20` waterproof probes (`4.7kΩ` pull-up to `3.3V`) |
| **Touch Interrupt** | `GPIO4` | `GT911` capacitive touch INT |
| **Touch Reset** | `CH422G EXIO1` | Onboard I2C expander |
| **LCD Backlight** | `CH422G EXIO2` | Onboard I2C expander |
| **LCD Enable** | `CH422G EXIO6` | Onboard I2C expander |

#### External PCF8574 (`0x20`) SSR & Relay Mapping
*(All SSR outputs are active-low / `inverted: true`; Alarm Buzzer is active-high / `inverted: false`.)*

| PCF8574 Pin | BrauNode Brew | BrauNode Ferm | BrauNode Tap |
| :--- | :--- | :--- | :--- |
| **P0** | Heater Element 1 (`slow_pwm`, 2s) | Heating SSR | Compressor / Cool SSR |
| **P1** | Heater Element 2 (`slow_pwm`, 2s) | Cooling SSR | Frost-Guard Heater SSR |
| **P2** | Recirculation Pump 1 | *Spare* | *Spare* |
| **P3** | Recirculation Pump 2 | *Spare* | *Spare* |
| **P4** | Piezo Alarm Buzzer | Piezo Alarm Buzzer | Piezo Alarm Buzzer |

#### BrauNode Tap — 6-Channel Load Cell Expansion (`TCA9548A @ 0x70`)
Connect a **TCA9548A** I2C multiplexer to `GPIO8` (SDA) / `GPIO9` (SCL). Attach one **SparkFun / Adafruit NAU7802** 24-bit ADC (`0x2A`) to each multiplexer channel:
* **Channel 0–5 (`SD0/SC0` – `SD5/SC5`):** Tap 1 through Tap 6 Load Cell ADCs (`E+`, `E-`, `A+`, `A-` wired to each keg platform's load cell).

### Headless Nodes (`Vault`, `Bridge`, `Dash`)
* **Board:** ESP32-S3-DevKitC-1 (`N16R8` — 16MB Quad Flash, 8MB Octal PSRAM).
* **External Wiring:** None required (USB-C 5V power only).
---

## Inter-Node REST API & mDNS Reference

All nodes expose **`GET /api/status`** for **BrauNode Dash** discovery and health monitoring.

| Endpoint | Method | Node | Purpose / Payload Summary |
| :--- | :--- | :--- | :--- |
| `/api/status` | `GET` | **All Nodes** | Standardized JSON telemetry (`node`, `name`, `status`, temps, timers, SSRs, stock) |
| `/brewcontrol` | `GET/POST` | **Brew** | Web dashboard, remote commands (`?cmd=start/stop/boil/confirm`), BeerXML upload |
| `/brew_handoff` | `POST` | **Ferm** | Receives batch metadata from Brew (`recipe`, `og`, `est_fg`, `vol_l`, `yeast`, `ferm_stages`) |
| `/ispindel` | `POST` | **Ferm** | Receives iSpindel or Bridge JSON (`name`, `temperature`, `gravity`, `battery`, `angle`, `RSSI`) |
| `/ferm_handoff` | `POST` | **Tap** | Receives finished beer from Ferm (`recipe`, `yeast`, `og`, `fg`, `vol_l`) & assigns free tap |
| `/api/kegs` | `GET` | **Vault** | Lists all available `KEG` slots in cellar inventory |
| `/api/withdraw?slot=X` | `POST` | **Vault** | Removes keg from slot `X` and returns its JSON metadata to **Tap** |
| `/api/deposit` | `POST` | **Vault** | Deposits packaged `KEG`, `BOTTLE`, or `CAN` items from **Ferm** |
| `/api/deduct` | `POST` | **Vault** | Subtracts BeerXML `MALT`, `HOP`, and `YEAST` quantities sent by **Brew** |
| `/api/route?id=X&ferm=Y` | `POST` | **Bridge** | Maps BLE hydrometer `X` (`TILT-RED`, `RAPT-MAC`) to target Ferm unit `Y` |
---

## Repository File Structure

    braunode/
    ├── images/
    │   └── braunode_logo.png      # 180x180 RGBA boot splash logo (used by Brew, Ferm, Tap)
    ├── braunode-brew.yaml         # BrauNode Brew main config
    ├── brew_helpers.h             # Brew Web UI HTML, BeerXML unpackers & array helpers
    ├── brew_scripts.yaml          # Brew PID, Mash-In, boilover & Vault/Ferm handoff logic
    ├── brew_ui.yaml               # Brew LVGL 800x480 touchscreen interface
    ├── braunode-ferm.yaml         # BrauNode Ferm main config
    ├── ferm_helpers.h             # Ferm Web UI HTML, JSON parsers & ABV math
    ├── ferm_scripts.yaml          # Ferm thermostat, safety interlocks & Tap/Vault handoffs
    ├── ferm_ui.yaml               # Ferm LVGL 480x800 portrait touchscreen interface
    ├── braunode-tap.yaml          # BrauNode Tap main config
    ├── tap_helpers.h              # Tap Web UI HTML & density-compensated weight math
    ├── tap_scripts.yaml           # Tap cooling thermostat, scale calibration & Vault pull logic
    ├── tap_ui.yaml                # Tap LVGL 800x480 digital taplist & scale calibration UI
    ├── braunode-vault.yaml        # BrauNode Vault headless inventory server
    ├── vault_helpers.h            # Vault SPA Web UI & inventory CRUD/deduction engine
    ├── braunode-bridge.yaml       # BrauNode Bridge headless BLE scanner & forwarder
    ├── bridge_helpers.h           # Bridge Web UI, Tilt iBeacon & RAPT Pill BLE decoders
    ├── braunode-dash.yaml         # BrauNode Dash headless mDNS aggregator & poller
    └── dash_helpers.h             # Dash SPA command center UI & node registry
---

## Quick Start & Flashing

1. **Prerequisites:** Install **ESPHome `2026.1.0` or newer**.
2. **Assets:** Place `braunode_logo.png` inside an `images/` folder in your ESPHome configuration directory alongside all `.yaml` and `.h` files.
3. **Compile & Flash:**

       esphome run braunode-brew.yaml
       esphome run braunode-ferm.yaml
       esphome run braunode-tap.yaml
       esphome run braunode-vault.yaml
       esphome run braunode-bridge.yaml
       esphome run braunode-dash.yaml

4. **First-Time Wi-Fi Setup:**
   * **Touchscreen Nodes (`Brew`, `Ferm`, `Tap`):** Tap **Wi-Fi Settings -> Scan Networks**, select your 2.4 GHz Wi-Fi, enter your password, and tap **Save**.
   * **Headless Nodes (`Vault`, `Bridge`, `Dash`):** Connect to each node's fallback hotspot (`BrauNode-Vault`, `BrauNode-Bridge`, `BrauNode-Dash`) to configure Wi-Fi credentials via the captive portal.
