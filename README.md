# LoRa32

## Version 1.0.0 — Persistent Configuration & Diagnostics

### Overview

Version 1.0.0 delivers core LoRa32 firmware featuring persistent NVS configuration storage, POST hardware diagnostics, an OLED status display, and Serial command management.

### Configuration

| Parameter | NVS Key | Description |
| :--- | :--- | :--- |
| Frequency | `frequency` | LoRa operating frequency in MHz (Default: `915.0`) |
| Bandwidth | `bandwidth` | LoRa signal bandwidth in kHz (Default: `125.00`) |
| Spreading Factor | `sf` | LoRa spreading factor SF6–SF12 (Default: `6`) |
| Coding Rate | `cr` | LoRa coding rate (Default: `4/5`) |
| Sync Word | `sync` | LoRa synchronization word (Default: `0x12`) |
| Transmit Power | `power` | LoRa transmission power in dBm (Default: `20`) |

*Schema version (`cfg_version`): `1`*

### Key Features

- **Persistent Storage:** Saves settings in ESP32 NVS with automatic default fallback on invalid inputs or first boot.
- **Serial Control:** Live updates, resets, and inspections via commands (`set`, `config_reset`, `config_show`, `version`).
- **POST Diagnostics:** Boot-time hardware checks for NVS, OLED, LoRa, and ADC modules, paired with runtime event logging (`self_test`, `log`).

### Release Details

- Firmware version: `1.0.0` | Git tag: `v1.0.0` | Schema: `1`
