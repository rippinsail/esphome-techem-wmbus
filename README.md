# esphome-techem-wmbus

ESPHome-based **Wireless M-Bus (wM-Bus, 868.95 MHz)** gateway for **LilyGO T-Beam v1.1 (SX1276)** to read **Techem heat cost allocators (HKV / FHKV)** and integrate them directly into **Home Assistant**.

## Features

- **Plug-and-Play AXP192 PMIC Init:** Automatically powers up `DCDC1` (OLED), `DCDC3` (ESP32), and `LDO2` (LoRa SX1276 3.3 V) on boot while disabling `LDO3` (GPS) to save power and heat.
- **Two-Phase Setup (Sniffer → Production):** Logs all received 868.95 MHz wM-Bus telegrams with RSSI and hex dumps, and displays live status on the 0.96" OLED.
- **Reverse-Engineered Techem Protocol Spec:** Full 51-byte frame specification for **Techem FHKV data III** (`0x80 / 0x69`, `CI=0xA0`), verified across 968 frames from 38 meters → see [docs/techem_fhkv_data_iii_protocol.md](docs/techem_fhkv_data_iii_protocol.md).

## Hardware

- **Board:** LILYGO TTGO T-Beam v1.1 (ESP32, AXP192 PMIC)
- **Radio:** Semtech **SX1276** (868 MHz — make sure an antenna is attached!)
- **Display:** OLED (I²C `0x3C`, standard SSD1306 128×64)

### Pinout (T-Beam v1.1 + SX1276)

| Function | Pin | Notes |
| :--- | :--- | :--- |
| I²C SDA / SCL | `GPIO21` / `GPIO22` | AXP192 (`0x34`) & OLED (`0x3C`) |
| SPI CLK / MISO / MOSI | `GPIO5` / `GPIO19` / `GPIO27` | SX1276 SPI bus |
| LoRa CS / RST | `GPIO18` / `GPIO23` | SX1276 Chip Select & Reset |
| LoRa IRQ (`DIO1`) | `GPIO33` | **Important:** `SzczepanLeon/esphome-components` requires `DIO1` (`GPIO33`), not `DIO0` (`GPIO26`) |
| AXP192 Power Rails | `Reg 0x12` / `0x28` | On boot: `DCDC1` (OLED), `DCDC3` (ESP32), `LDO2` (LoRa 3.3 V) ON; `LDO3` (GPS) OFF |

## Quick Start

### 1. Create `secrets.yaml`

```bash
cp secrets.yaml.example secrets.yaml
# Fill in your Wi-Fi credentials, API key, and OTA password
```

Generate a valid 32-byte Base64 ESPHome API encryption key:

```bash
python3 -c "import os, base64; print(base64.b64encode(os.urandom(32)).decode())"
```

### 2. Build locally (via `uv`) or in Home Assistant ESPHome Device Builder

```bash
uv sync
uv run esphome config tbeam-wmbus.yaml
```

*(Alternatively, copy `tbeam-wmbus.yaml` and `meters/techem.yaml` into `/config/esphome/` to manage and update the board directly from Home Assistant's ESPHome Device Builder.)*

### 3. Initial USB Flash & Sniffer Logs

> **Note:** Use a **USB data cable** (not charge-only). On Linux the T-Beam typically shows up as `/dev/ttyUSB0` or `/dev/ttyACM0` (CP210x / CH9102).

```bash
uv run esphome run tbeam-wmbus.yaml
```

Received frames appear in the debug log as:

```text
[D][wmbus_sniffer]: wM-Bus Frame | RSSI: -72 dBm | Len: 48 | HEX: ...
```

### 4. Phase 2: Add Your Techem Meters

1. Paste captured hex frames into [wmbusmeters.org](https://wmbusmeters.org/) to verify the meter ID, driver (e.g. `fhkvdataiii`), and available fields.
2. Copy the template: `cp meters/techem.yaml.example meters/techem.yaml` and enter your meter IDs (`meters/techem.yaml` is gitignored).
3. Uncomment the `packages:` block at the bottom of `tbeam-wmbus.yaml` and flash via OTA (`uv run esphome run tbeam-wmbus.yaml`).
4. Home Assistant will automatically discover the device under **Settings → Devices & Services → ESPHome**.

## License

MIT — see [LICENSE](LICENSE).
