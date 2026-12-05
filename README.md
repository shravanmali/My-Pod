# My-Pod
Hi! I'm Shravan Mali, an 18-year-old student and maker from India. This is My-Pod, A retro, handcrafted DIY music player inspired by the classic Apple iPod, built with modern components, an IPS display, physical rotary scroll wheel with haptic feedback, and a layered wooden MDF body - from scratch for [Hack Club Phantom](https://phantom.hackclub.com/projects/5693).

## Features
- **Display:** 1.69" 240x280 IPS color screen (ST7789)
- **Navigation:** Physical 360-degree rotary encoder with push-button select
- **Haptics & Audio:** Vibration motor pulse on every wheel tick + acoustic click
- **Audio Output:** Bluetooth wireless audio + 3.5mm wired headphone jack
- **Enclosure:** Layered 2.1mm MDF wood sandwich chassis (pocket sized)
- **Sensors:** LDR ambient light sensor for automatic screen dimming
- **Power:** Li-Po rechargeable battery with USB-C charging board and slide switch

## Custom PCB & Hardware Architecture
- **Why `ESP32-S3-WROOM-1 (N16R8)`:** Instant `<1s` boot, **14–35+ hr** battery life on `2× 1300mAh` parallel LiPos (`1S2P`), native USB-C flashing, built-in ADC (for LDR & battery `%`), and 8MB PSRAM.
- **Audio & Calling:** On-board `PCM5102A` I2S Hi-Res DAC + 3.5mm jack (for wired IEMs), `KCX-BT003-V1.1` Bluetooth TX (for wireless headphones), and `INMP441` I2S mic (for local JioFiber SIP calling from [Aura-v0](https://github.com/shravanmali/Aura-v0)).
- **Controls & Power (`44 × 82 mm` 2-Layer PCB / `48 × 87 × 19 mm` Case):** Horizontal 1.69" ST7789V2 IPS (`280×240`), smooth modded `EC11` rotary wheel, 3 bezel buttons (`VOL`, `SEEK`, `BACK`) + 2 wheel buttons (`LEFT`, `RIGHT`), 3-position `OFF / ON / HOLD` slide switch, `TP4056` + `AO3401A` Power-Path + `AP2112K-3.3` LDO, and reserved `QI_PAD` wireless charging.

## Hardware Files & Media
- **Schematic PDF:** [mypod_schematic.pdf](hardware/mypod_pcb/jlcpcb/mypod_schematic.pdf)
- **PCB Layout PDF:** [mypod_pcb.pdf](hardware/mypod_pcb/jlcpcb/mypod_pcb.pdf)
- **JLCPCB Gerbers:** [mypod_gerbers.zip](hardware/mypod_pcb/jlcpcb/mypod_gerbers.zip)
- **JLCPCB SMD BOM:** [jlcpcb_bom.csv](hardware/mypod_pcb/jlcpcb/jlcpcb_bom.csv)
- **JLCPCB Pick & Place (CPL):** [jlcpcb_cpl.csv](hardware/mypod_pcb/jlcpcb/jlcpcb_cpl.csv)
- **Full Bill of Materials:** [BOM.md](BOM.md)
- **KiCad Source:** [mypod_pcb.kicad_sch](hardware/mypod_pcb/mypod_pcb.kicad_sch/)
- **3D PCB Render (Front & Back):**

| Front View | Back View |
| :---: | :---: |
| ![My-Pod PCB Front](front%20.png) | ![My-Pod PCB Back](back.png) |

- **MDF / 3D Enclosure CAD (`48 × 87 × 19 mm`):** [My-Pod_case.step](My-Pod_case.step) • **PCB 3D STEP:** [mypod_pcb.step](hardware/mypod_pcb/jlcpcb/mypod_pcb.step)

![My-Pod 3D Case Render](case_render.jpg)
- **Prototype Demo Video:** [Watch on YouTube](https://youtube.com/shorts/Eq0W24e-GCE?si=M--zrwWdjxrdrA8l)

## Project Roadmap
1. **Virtual UI & Simulator:** Build and test the 240x280 screen UI and rotary menu navigation in Python.
2. **ESP32-S3 Hardware Prototype:** Wire up the screen, encoder, haptics, and test controls on breadboard. (originally the plain was to use Raspberry Pi 02 W but see the avablity of thet in India I droped it and sticked with the ESP32-S3)
3. **Easy Songs Download :** User can dowanload the songs directly by only typing the name of the song in the web server running on ESP32 (in progress not still bulding the feature - will start) . 
4. **MDF Wooden Enclosure:** Cut and layer the 6 sheets of 2.1mm MDF to form the pocket body.
5. **Final Polish:** Assemble, varnish the wood, and load albums.


## Quick Start

### 1. Desktop Simulator
```bash
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install pygame
.\.venv\Scripts\python.exe simulator.py
```
* **Controls:** Wheel / `Up`/`Down` = Scroll • `Enter`/`Space` = Select • `V` + Wheel = Volume • `S` + Wheel = Seek • `H` = Home • `R` = 1:1 Real Size • `Backspace` = Back

### 2. ESP32-S3 Hardware Prototype (MicroPython)
1. Wire the Waveshare 1.69" LCD and KY-040 encoder using [esp32/PINOUT.md](esp32/PINOUT.md).
2. Upload the firmware files and run (replace `COM6` with your port):
```bash
.\.venv\Scripts\mpremote.exe connect COM6 fs cp esp32/st7789_fb.py :st7789_fb.py + fs cp esp32/main.py :main.py + reset
```
