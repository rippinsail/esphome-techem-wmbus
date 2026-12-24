# Techem FHKV data III (`0x80 / 0x69`, `CI=0xA0`) — Reverse-Engineered 51-Byte Frame Specification

Verified on **2026-12-17** using a 2-hour capture of **968 frames** from **38 different Techem heat cost allocators** (`0` mismatches, `100%` consistency).

## Frame Layout (51 bytes after 3-out-of-6 decoding & CRC trimming)

| Byte Offset | Length | Type | Meaning |
| :--- | :---: | :--- | :--- |
| `0` | 1 | `uint8` | L-Field (`0x32` = 50) |
| `1` | 1 | `uint8` | C-Field (`0x44` = SND-NR) |
| `2..3` | 2 | `uint16 LE` | Manufacturer (`0x5068` = `TCH`, Techem) |
| `4..7` | 4 | `BCD LE` | 8-digit meter ID |
| `8` | 1 | `uint8` | Version (`0x69`) |
| `9` | 1 | `uint8` | Device type (`0x80` = FHKV data III) |
| `10` | 1 | `uint8` | CI-Field (`0xA0` = proprietary Techem) |
| `11` | 1 | `uint8` | Status byte (`0x11` normal; `0x91` = bit 7 set, likely fault/tamper flag) |
| `12..13` | 2 | `uint16 LE` | `previous_date` (bits `0..4`: day, `5..8`: month, `9..14`: year − 2000; e.g. `2025-12-31`) |
| `14..15` | 2 | `uint16 LE` | `previous_hca` (prior-year closing reading in HCA) |
| `16..17` | 2 | `uint16 LE` | `current_date` (bits `4..8`: day, `9..12`: month; bits `0..3` always `0`) |
| `18..19` | 2 | `uint16 LE` | `current_hca` (current-year reading in HCA, updates once daily at midnight) |
| `20..21` | 2 | `uint16 LE` | `temp_room_c × 100` (ambient sensor in `0.01 °C`, live updates every ~4 min) |
| `22..23` | 2 | `uint16 LE` | `temp_radiator_c × 100` (radiator sensor in `0.01 °C`, live updates every ~4 min) |
| **`24`** (`tb[0]`) | 1 | `uint8` | **Current half-month** (since last 1st or 16th, scaled by `scale`) |
| **`25`** (`tb[1]`) | 1 | `uint8` | **Copy of most recently completed half-month** (`tb[1] == tb[3]` in `968/968` frames) |
| **`26`** (`tb[2]`) | 1 | `uint8` | **Scale index:** `scale = tb[2] + 1` (`0 → ×1`, `1 → ×2`, `2 → ×3` once a half-month exceeds 255 HCA) |
| **`27..50`** (`tb[3..26]`) | 24 | `24 × uint8` | **24 completed half-months (full 12 months backwards!)**, `tb[3]` = most recent completed half-month, `tb[26]` = 24th half-month back |

## Verification Formula (verified on 968 / 968 frames)

Let `N` be the number of completed half-months in the current billing year (e.g. on December 17: `N = 23`, covering `Jan 01–15` through `Dec 01–15`):

$$\text{current\_hca} = \left(\text{tb}[0] + \sum_{i=3}^{3+N-1} \text{tb}[i]\right) \times (\text{tb}[2] + 1) + r, \quad r \in [0, \text{scale}-1]$$

## Radio Behavior (2-hour capture)

- **Transmit interval:** ~`241–248 s` (~4 minutes) per meter.
- **Live bytes:** Only bytes `20..23` (`temp_room_c` & `temp_radiator_c`) change during the day at the ~4-minute cadence.
- **Consumption updates:** `current_hca` and `tb[0]` remain constant during the day and roll over once per day at the meter's daily cutoff.
