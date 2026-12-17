**BrauNode** is currently under closed testing, but will be made public when tested somewhat thoroughly (hopefully at the end of Q1 2027).
For now (2026-12-12), all software is working but requires testing with final hardware.
Also working on 3D Printed enclosures for each node.

**Update 2026-12-18**: Some bugfixes for all nodes while "drytesting" the last few days. Currently focusing on BrauNode Dash and how the telemetry/graphs are presented. The 3D Printed enclosures are also taking shape, you will need to be able to print in both ABS and TPU. GX12-3 connectors for all DS18B20 sensors, as well as PowerCon connectors for everything 230v. Currently have a system with 7 nodes (2xBrew, 2xFerm, Tap, Vault and Bridge) + Dash up and running.

<p align="center">
<img width="298" height="267" alt="braunode_emblem" src="https://github.com/user-attachments/assets/22f5a6cb-c973-4ac0-a018-766cb9986261" />
</p>

# BrauNode — Modular ESP32-S3 Brewery Automation

**BrauNode** is an open, offline-resilient brewery automation ecosystem built on **ESPHome** and **LVGL**. Each module runs independently on ESP32-S3 hardware with flash-persisted state and local web UIs, while automatically discovering sibling nodes via **mDNS** (`_braunode-*._tcp`) and exchanging lightweight **HTTP JSON** handoffs.

## Ecosystem Repositories

| Repository | Hardware | Role | Web UI |
| :--- | :--- | :--- | :--- |
| [**braunode-brew**](https://github.com/DByhlin/braunode-brew) | Waveshare ESP32-S3-Touch-LCD-7 (`800×480`) | Universal AIO & Braumeister mash/boil PID controller & BeerXML importer | `/brewcontrol` |
| [**braunode-ferm**](https://github.com/DByhlin/braunode-ferm) | Waveshare ESP32-S3-Touch-LCD-7 (`480×800`) | 4-stage fermentation controller with iSpindel (or Tilt/Rapt Pill through BrauNode Bridge) & DS18B20 dual-sensor failover | `/fermcontrol` |
| [**braunode-tap**](https://github.com/DByhlin/braunode-tap) | Waveshare ESP32-S3-Touch-LCD-7 (`800×480`) | Kegerator climate controller & 6-channel NAU7802 load-cell digital taplist | `/tapcontrol` |
| [**braunode-vault**](https://github.com/DByhlin/braunode-vault) | ESP32-S3-DevKitC-1 (`N16R8`, Headless) | Cellar keg/bottle/can & raw ingredient inventory database. Also includes a rudimentary recipe creator. | `/vault` |
| [**braunode-bridge**](https://github.com/DByhlin/braunode-bridge) | ESP32-S3-DevKitC-1 (`N16R8`, Headless) | Passive BLE-to-Wi-Fi gateway for Tilt & RAPT Pill hydrometers | `/bridge` |
| [**braunode-dash**](https://github.com/DByhlin/braunode-dash) | ESP32-S3-DevKitC-1 (`N16R8`, Headless) | Auto-discovering brewery command center aggregating all active nodes | `/dash` |

## End-to-End Brew Lifecycle

1. **Recipe & Stock Deduction:** Upload a BeerXML file to **BrauNode Brew** and deduct malts, hops, and yeast from **BrauNode Vault** (`POST /api/deduct`).
2. **Hot-Side Brewing:** Run automated strike heating, Mash-In confirmation, multi-step mashing, and soft-ramp boilover-protected boiling on **BrauNode Brew**, then hand off batch specs (`OG`, `FG`, volume, yeast, fermentation schedule) to **BrauNode Ferm** (`POST /brew_handoff`).
3. **Fermentation & Telemetry:** **BrauNode Ferm** regulates heating/cooling SSRs using live gravity/temp telemetry pushed from **iSpindel** or **BrauNode Bridge** (`POST /ispindel` from Tilt / RAPT Pill).
4. **Packaging & Pouring:** Deposit finished kegs, bottles, or cans into **BrauNode Vault** (`POST /api/deposit`) or transfer directly to **BrauNode Tap** (`POST /ferm_handoff`). **BrauNode Tap** can also browse and withdraw cellar kegs from **Vault** (`GET /api/kegs` -> `POST /api/withdraw`) and track live pours via 6 load cells.
5. **Unified Monitoring:** **BrauNode Dash** discovers all active nodes on the network and polls `GET /api/status` for a single-screen brewery overview.

---

## Disclaimer & Safety Notice

* **AI-Assisted Development:** This software and configuration suite was created using AI-assisted ("vibe-coded") development. While tested on live hardware, it may contain edge-case bugs or unintended behavior. Review, test, and verify all configurations thoroughly before relying on them for unattended operation.
* **Mains Voltage & Hardware Safety:** **BrauNode** projects interface with 230V/120V AC mains electricity, high-wattage heating elements, liquids, and refrigeration compressors. Improper wiring or component selection can result in electric shock, fire, property damage, or severe injury. Only qualified individuals should work with mains-voltage wiring, and all builds must include appropriate physical safety devices (GFCI/RCD breakers, proper earthing, thermal fuses, and rated SSR heatsinks).
* **No Warranty / Limitation of Liability:** This project is provided **"AS IS"**, without warranty of any kind, express or implied. In no event shall the author(s) or contributors be held liable for any claim, damages, hardware failure, spoiled batches, or other liability arising from the use or misuse of this software or wiring documentation. Use entirely at your own risk.
