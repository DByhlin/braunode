# BrauNode — Modular ESP32-S3 Brewery Automation

**BrauNode** is an open, offline-resilient brewery automation ecosystem built on **ESPHome** and **LVGL**. Each module runs independently on ESP32-S3 hardware with flash-persisted state and local web UIs, while automatically discovering sibling nodes via **mDNS** (`_braunode-*._tcp`) and exchanging lightweight **HTTP JSON** handoffs.

## Ecosystem Repositories

| Repository | Hardware | Role | Web UI |
| :--- | :--- | :--- | :--- |
| [**braunode-brew**](https://github.com/DByhlin/braunode-brew) | Waveshare ESP32-S3-Touch-LCD-7 (`800×480`) | Universal AIO & Braumeister mash/boil PID controller & BeerXML importer | `/brewcontrol` |
| [**braunode-ferm**](https://github.com/DByhlin/braunode-ferm) | Waveshare ESP32-S3-Touch-LCD-7 (`480×800`) | 4-stage fermentation controller with iSpindel & DS18B20 dual-sensor failover | `/fermcontrol` |
| [**braunode-tap**](https://github.com/DByhlin/braunode-tap) | Waveshare ESP32-S3-Touch-LCD-7 (`800×480`) | Kegerator climate controller & 6-channel NAU7802 load-cell digital taplist | `/tapcontrol` |
| [**braunode-vault**](https://github.com/DByhlin/braunode-vault) | ESP32-S3-DevKitC-1 (`N16R8`, Headless) | Cellar keg/bottle/can & raw ingredient inventory database | `/vault` |
| [**braunode-bridge**](https://github.com/DByhlin/braunode-bridge) | ESP32-S3-DevKitC-1 (`N16R8`, Headless) | Passive BLE-to-Wi-Fi gateway for Tilt & RAPT Pill hydrometers | `/bridge` |
| [**braunode-dash**](https://github.com/DByhlin/braunode-dash) | ESP32-S3-DevKitC-1 (`N16R8`, Headless) | Auto-discovering brewery command center aggregating all active nodes | `/dash` |

## End-to-End Brew Lifecycle

1. **Recipe & Stock Deduction:** Upload a BeerXML file to **BrauNode Brew** and deduct malts, hops, and yeast from **BrauNode Vault** (`POST /api/deduct`).
2. **Hot-Side Brewing:** Run automated strike heating, Mash-In confirmation, multi-step mashing, and soft-ramp boilover-protected boiling on **BrauNode Brew**, then hand off batch specs (`OG`, `FG`, volume, yeast, fermentation schedule) to **BrauNode Ferm** (`POST /brew_handoff`).
3. **Fermentation & Telemetry:** **BrauNode Ferm** regulates heating/cooling SSRs using live gravity/temp telemetry pushed from **iSpindel** or **BrauNode Bridge** (`POST /ispindel` from Tilt / RAPT Pill).
4. **Packaging & Pouring:** Deposit finished kegs, bottles, or cans into **BrauNode Vault** (`POST /api/deposit`) or transfer directly to **BrauNode Tap** (`POST /ferm_handoff`). **BrauNode Tap** can also browse and withdraw cellar kegs from **Vault** (`GET /api/kegs` -> `POST /api/withdraw`) and track live pours via 6 load cells.
5. **Unified Monitoring:** **BrauNode Dash** discovers all active nodes on the network and polls `GET /api/status` for a single-screen brewery overview.
