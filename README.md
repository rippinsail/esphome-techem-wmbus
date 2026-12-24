# esphome-techem-wmbus

ESPHome-basiertes **Wireless M-Bus (wM-Bus, 868,95 MHz)** Gateway für **LilyGO T-Beam v1.1 (SX1276)** zum Auslesen von **Techem-Heizkostenverteilern (HKV)** und direkter Einbindung in **Home Assistant**.

## Features

- **Plug-and-Play AXP192 PMIC-Init:** Schaltet beim Boot automatisch `DCDC1` (OLED), `DCDC3` (ESP32) und `LDO2` (LoRa SX1276 3,3 V) ein und `LDO3` (GPS) aus (spart Strom & Wärme).
- **Phase-1 Sniffer + Phase-2 Produktivbetrieb:** Loggt empfangene 868,95-MHz-wM-Bus-Telegramme mit RSSI & Hex-Dump und zeigt Live-Status am 0,96"-OLED.
- **Reverse-Engineerte Techem-Protokolldoku:** Vollständige 51-Byte-Frame-Spezifikation für **Techem FHKV data III** (`0x80 / 0x69`, `CI=0xA0`), verifiziert über 968 Frames von 38 Zählern → siehe [docs/techem_fhkv_data_iii_protocol.md](docs/techem_fhkv_data_iii_protocol.md).

## Hardware

- **Board:** LILYGO TTGO T-Beam v1.1 (ESP32, AXP192 PMIC)
- **Funkchip:** Semtech **SX1276** (868 MHz, Antenne angeschlossen!)
- **Display:** OLED (I²C `0x3C`, Standard SSD1306 128×64)

### Pinout (T-Beam v1.1 + SX1276)

| Funktion | Pin | Hinweis |
| :--- | :--- | :--- |
| I²C SDA / SCL | `GPIO21` / `GPIO22` | AXP192 (`0x34`) & OLED (`0x3C`) |
| SPI CLK / MISO / MOSI | `GPIO5` / `GPIO19` / `GPIO27` | SX1276 SPI-Bus |
| LoRa CS / RST | `GPIO18` / `GPIO23` | SX1276 Chip Select & Reset |
| LoRa IRQ (`DIO1`) | `GPIO33` | **Wichtig:** `SzczepanLeon/esphome-components` nutzt `DIO1` (`GPIO33`), nicht `DIO0` (`GPIO26`) |
| AXP192 Power Rails | `Reg 0x12` / `0x28` | Beim Boot: `DCDC1` (OLED), `DCDC3` (ESP32), `LDO2` (LoRa 3,3 V) AN; `LDO3` (GPS) AUS |

## Schnellstart

### 1. Secrets anlegen

```bash
cp secrets.yaml.example secrets.yaml
# WLAN-Daten, API-Key & OTA-Passwort in secrets.yaml eintragen
```

Einen gültigen 32-Byte Base64 API-Key erzeugst du mit:

```bash
python3 -c "import os, base64; print(base64.b64encode(os.urandom(32)).decode())"
```

### 2. Lokale ESPHome-Umgebung (via `uv`) oder ESPHome Device Builder

```bash
uv sync
uv run esphome config tbeam-wmbus.yaml
```

*(Alternativ `tbeam-wmbus.yaml` und `meters/techem.yaml` direkt nach `/config/esphome/` im Home Assistant ESPHome Device Builder kopieren.)*

### 3. Erstmalig per USB flashen & Sniffer-Log beobachten

> **Hinweis:** Ein **USB-Datenkabel** (kein reines Ladekabel!) verwenden. Unter Linux erscheint der T-Beam typischerweise als `/dev/ttyUSB0` oder `/dev/ttyACM0` (CP210x / CH9102).

```bash
uv run esphome run tbeam-wmbus.yaml
```

Im Log erscheinen empfangene Pakete als:

```text
[D][wmbus_sniffer]: wM-Bus Frame | RSSI: -72 dBm | Len: 48 | HEX: ...
```

### 4. Phase 2: Techem-Zähler einbinden

1. Empfangene Hex-Frames aus dem Log auf [wmbusmeters.org](https://wmbusmeters.org/) einfügen, um Zähler-ID, Treiber (z. B. `fhkvdataiii`) und verfügbare Felder zu prüfen.
2. `cp meters/techem.yaml.example meters/techem.yaml` und deine Zähler-IDs eintragen (`meters/techem.yaml` steht in `.gitignore`).
3. In `tbeam-wmbus.yaml` den `packages:`-Block einkommentieren und per OTA flashen (`uv run esphome run tbeam-wmbus.yaml`).
4. In Home Assistant unter **Einstellungen → Geräte & Dienste → ESPHome** wird das Gerät automatisch erkannt.

## Lizenz

MIT — siehe [LICENSE](LICENSE).
