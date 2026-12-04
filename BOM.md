# My-Pod — Bill of Materials (BOM)

Custom **ESP32-S3-WROOM-1 (N16R8)** portable music player (`44 × 82 mm` 2-layer PCB, `48 × 87 × 19 mm` enclosure).

---

## 1. Parts to Order

| Part / Item | Qty | Vendor / Source | Est. Unit | Est. Total (USD) | Notes |
| :--- | :---: | :--- | :---: | :---: | :--- |
| **JLCPCB Economic PCBA** (5× Bare + 2× Top-Side SMD Assembled + Shipping) | 1 order | [JLCPCB](https://jlcpcb.com) | \$48.00 | **\$48.00** | Includes `PCM5102APWR`, `TP4056`, `AP2112K-3.3`, `USB-C` (`C165948`), `MicroSD` (`DM3AT-SF-PEJM5`), `AO3401A`, `MMBT3904`/`MMBT2222A`, `SS34`, `1N4148WS`, LEDs, `0603` R/C |
| **`ESP32-S3-WROOM-1-N16R8`** (Bare Module, 16MB Flash + 8MB PSRAM) | 2 | Robu.in | \$5.00 | **\$10.00** | Hand-soldered onto `U3` (`1.27 mm` castellated pads) |
| **`KCX-BT003-V1.1`** Bluetooth Audio Transmitter (TX) | 1 | [ElectronicsComp](https://www.electronicscomp.com/bluetooth-audio-transmitter-module-kcx-bt003-v1.1) | ~\$3.50 | **~\$3.50** | ₹280; UART `AT+SCAN` + stereo TX |
| **`INMP441`** I2S MEMS Microphone Module | 1 | Robu.in / ElectronicsComp | ~\$1.60 | **~\$1.60** | For local JioFiber SIP calling (`Aura-v0`) |
| **`3.7V 1300mAh`** LiPo Battery (`30 × 40 mm`, JST-PH 2.0) | 2 | Robu.in / ElectronicsComp | ~\$5.00 | **~\$10.00** | Wired in parallel (`1S2P` = `2600mAh`) on back |
| **3.5mm Audio Jack (`PJ320D`), 7× `6×6mm` Tactile Buttons, 1× 4-Leg Slide Switch, JST-PH & Pin Headers** | 1 set | Robu.in / ElectronicsComp | ~\$3.50 | **~\$3.50** | Hand-soldered THT controls & connectors |
| **2.1mm MDF Enclosure Sheets + M2 Screws / Standoffs** | 1 set | Local / Hardware Store | ~\$4.00 | **~\$4.00** | Layered pocket enclosure (`48 × 87 × 19 mm`) |
| **Estimated Order Total** | | | | **~\$80.60** | |

---

## 2. Parts Already on Desk (\$0)

| Part / Item | Qty | Notes |
| :--- | :---: | :--- |
| **Waveshare 1.69" 240×280 ST7789V2 IPS Display** | 1 | Mounted horizontally (`280×240`) on 4× M2 holes (`32 × 25 mm`) |
| **`EC11` Rotary Encoder** | 1 | Modded (detent removed) for smooth zero-click spin + push select |
| **`1027` Coin Vibration Motor** | 1 | Driven from `VBAT` via NPN transistor + `1N4148WS` flyback |
| **Piezo Buzzer** | 1 | Click audio feedback |
| **`5mm` LDR Sensor** | 1 | Auto-brightness divider on `IO2` |
| **microSD Card** | 1 | Music storage (`FAT32`) |

---

## 3. Optional Future Upgrade (`QI_PAD` Reserved on PCB)

| Part / Item | Qty | Vendor / Source | Est. Total (USD) | Notes |
| :--- | :---: | :--- | :---: | :--- |
| **5V 2A Wireless Charging Coil Pair** (12V TX + 5V RX) | 1 | Robu.in (`R271735`) | ~\$7.00 (₹579) | Solders onto reserved `QI_PAD` (`J2`) later |

---

## Fabrication Files
- [mypod_gerbers.zip](hardware/mypod_pcb/jlcpcb/mypod_gerbers.zip)
- [jlcpcb_bom.csv](hardware/mypod_pcb/jlcpcb/jlcpcb_bom.csv)
- [jlcpcb_cpl.csv](hardware/mypod_pcb/jlcpcb/jlcpcb_cpl.csv)
- [mypod_schematic.pdf](hardware/mypod_pcb/jlcpcb/mypod_schematic.pdf)
- [mypod_pcb.pdf](hardware/mypod_pcb/jlcpcb/mypod_pcb.pdf)
