# Techem FHKV data III (`0x80 / 0x69`, `CI=0xA0`) — Reverse-Engineered 51-Byte Frame Specification

Verifiziert am **17.12.2026** über eine 2-Stunden-Messung mit **968 Frames** von **38 verschiedenen Techem-Heizkostenverteilern** (`0` Abweichungen, `100 %` Konsistenz).

## Frame-Aufbau (51 Bytes nach 3-aus-6-Dekodierung & CRC-Trimming)

| Byte-Offset | Länge | Typ | Bedeutung |
| :--- | :---: | :--- | :--- |
| `0` | 1 | `uint8` | L-Field (`0x32` = 50) |
| `1` | 1 | `uint8` | C-Field (`0x44` = SND-NR) |
| `2..3` | 2 | `uint16 LE` | Hersteller (`0x5068` = `TCH`, Techem) |
| `4..7` | 4 | `BCD LE` | 8-stellige Zähler-ID |
| `8` | 1 | `uint8` | Version (`0x69`) |
| `9` | 1 | `uint8` | Gerätetyp (`0x80` = FHKV data III) |
| `10` | 1 | `uint8` | CI-Field (`0xA0` = proprietär Techem) |
| `11` | 1 | `uint8` | Status-Byte (`0x11` normal; `0x91` = Bit 7 gesetzt, vermutlich Fehler-/Demontage-Flag) |
| `12..13` | 2 | `uint16 LE` | `previous_date` (Bit `0..4`: Tag, `5..8`: Monat, `9..14`: Jahr − 2000; z. B. `2025-12-31`) |
| `14..15` | 2 | `uint16 LE` | `previous_hca` (Vorjahresendstand in HCA) |
| `16..17` | 2 | `uint16 LE` | `current_date` (Bit `4..8`: Tag, `9..12`: Monat; Bit `0..3` immer `0`) |
| `18..19` | 2 | `uint16 LE` | `current_hca` (aktueller Jahresstand in HCA, Update 1× täglich um Mitternacht) |
| `20..21` | 2 | `uint16 LE` | `temp_room_c × 100` (Raumfühler in `0,01 °C`, Live-Update alle ~4 Min.) |
| `22..23` | 2 | `uint16 LE` | `temp_radiator_c × 100` (Heizkörperfühler in `0,01 °C`, Live-Update alle ~4 Min.) |
| **`24`** (`tb[0]`) | 1 | `uint8` | **Laufender Halbmonat** (seit letztem 1. oder 16., skaliert durch `scale`) |
| **`25`** (`tb[1]`) | 1 | `uint8` | **Kopie des zuletzt abgeschlossenen Halbmonats** (`tb[1] == tb[3]` in `968/968` Frames) |
| **`26`** (`tb[2]`) | 1 | `uint8` | **Skalierungs-Index:** `scale = tb[2] + 1` (`0 → ×1`, `1 → ×2`, `2 → ×3` sobald ein Halbmonat > 255 HCA überschreitet) |
| **`27..50`** (`tb[3..26]`) | 24 | `24 × uint8` | **24 abgeschlossene Halbmonate (12 volle Monate rückwärts!)**, `tb[3]` = jüngster abgeschlossener Halbmonat, `tb[26]` = 24. Halbmonat zurück |

## Kontrollformel (verifiziert auf 968 / 968 Frames)

Sei `N` die Anzahl bereits abgeschlossener Halbmonate im laufenden Jahr (z. B. am 17. Dezember: `N = 23`, also `Jan 01–15` bis `Dez 01–15`):

$$\text{current\_hca} = \left(\text{tb}[0] + \sum_{i=3}^{3+N-1} \text{tb}[i]\right) \times (\text{tb}[2] + 1) + r, \quad r \in [0, \text{scale}-1]$$

## Funk-Verhalten (2h-Messung)

- **Sendetakt:** ~`241–248 s` (~4 Minuten) pro Zähler.
- **Live-Bytes:** Ausschließlich Bytes `20..23` (`temp_room_c` & `temp_radiator_c`) ändern sich untertags im 4-Minuten-Takt.
- **Verbrauchs-Update:** `current_hca` und `tb[0]` bleiben untertags konstant und werden täglich zum Stichtags-/Tageswechsel aktualisiert.
