# SpotiDisplay

A small, portable **round touchscreen** that controls Spotify on your Mac. It shows the current song, artist and progress, and you can **play/pause, skip, go back and rewind 10 s** right from the screen.

I made it so I can control my music while I'm at my desk without reaching for my phone, in a small, stylish device that I can take anywhere.

> ⚠️ **Only works with the Spotify app on macOS.** A small Python script on your Mac talks to Spotify (with AppleScript) and sends the info to the display over Wi-Fi.

---

## How it works
```mermaid
flowchart LR
    S[Spotify app on Mac] <-->|AppleScript| P[spotify_bridge.py on your Mac]
    P <-->|Wi-Fi / HTTP| E[XIAO ESP32-S3 web server]
    E --> D[1.28in round touch display]
    D -->|touch: play/pause, next, prev, -10s| E
```

---

## Bill of Materials

| # | Item | Qty | Link | Price (USD) |
|---|------|-----|------|-------------|
| 1 | Seeed Studio XIAO ESP32-S3 (comes with the Wi-Fi antenna) | 1 | [Seeed Studio](https://www.seeedstudio.com/XIAO-ESP32S3-p-5627.html) | $8 |
| 2 | Seeed Studio 1.28" Round Touch Display for XIAO | 1 | [Seeed Studio](https://www.seeedstudio.com/1-28-Round-Touch-Display-for-Seeed-Studio-XIAO-ESP32.html) | $18 |
| 3 | 3.7 V 1000 mAh LiPo with **JST 1.25 (PH1.25)** connector (optional, for wireless use) | 1 | [Amazon](https://www.amazon.com/dp/B0DPZVBKMY) | $8 |
| 4 | M3 × 16 mm socket head cap screws (+3 optional) | 2 | [McMaster-Carr](https://www.mcmaster.com/products/socket-head-screws/) | $5 |
| | **Total (parts)** | | | **~$31 with battery, ~$23 without** |
| — | 3D printer + filament (tool – I used a Bambu Lab A1 mini) | 1 | [Bambu Lab](https://us.store.bambulab.com/products/a1-mini) | ~$200 |

*The BOM is also in [`BOM.csv`](BOM.csv).*

---

## Wiring
**No soldering or jumper wires are needed.** Everything plugs together.

### Connections
| # | Part | Plugs into | How |
|---|------|------------|-----|
| 1 | **XIAO ESP32-S3** | The **female headers on the back of the Round Display** | Push the XIAO's pins straight into the display's headers, using the orientation shown in Seeed's [Round Display getting started guide](https://wiki.seeedstudio.com/get_start_round_display/). |
| 2 | **Wi-Fi antenna** | The **U.FL antenna connector on the XIAO ESP32-S3** | Press the small round connector straight down until it clicks. |
| 3 | **LiPo battery (+ red / − black)** | The **2-pin JST 1.25 battery connector on the back of the Round Display** | Plug the battery's JST plug into it. Red goes to **+**, black to **−**. |
| 4 | **Power switch** | On the Round Display | **ON** = the battery powers the display and the XIAO. **OFF** = everything turns off. |

Charging: the battery charges through the **XIAO's USB-C port**. The Round Display has a charge chip built in.

### Pins the display uses (all through the header, for reference)
| Signal | XIAO pin |
|--------|----------|
| Display CS | D1 |
| Display RST | D2 |
| Display DC | D3 |
| Touch SDA | D4 |
| Touch SCL | D5 |
| Backlight | D6 |
| SPI SCK | D8 |
| SPI MISO | D9 |
| SPI MOSI | D10 |
| Battery | display's JST 1.25 connector (not a XIAO pin) |

Original diagram:

<img width="805" height="415" alt="Screenshot 2026-08-17 at 3 57 43 PM" src="https://github.com/user-attachments/assets/ad48c135-7e59-4ee0-a673-b7751bee2fee" />

---

## Files
```
CAD/   → STEP + STL for top, bottom and bottom cover
CODE/
├── SpotiDisplay_Code_Final.ino  → ESP32-S3 sketch (Arduino IDE)
├── driver.h                     → display config for Seeed_GFX
└── spotify_bridge.py            → script that runs on your Mac
```

---

## Setup

### 1. Flash the display
1. Install the **Arduino IDE** and add the **esp32** boards package. Select **XIAO_ESP32S3** as the board.
2. Install the **Seeed_Arduino_RoundDisplay** and **GFX Library for Arduino** libraries.
3. Open `CODE/SpotiDisplay_Code_Final.ino` (keep `driver.h` in the same folder).
4. Change `WIFI_NAME` and `WIFI_PASSWORD` to your Wi-Fi.
5. Upload, then open the **Serial Monitor (115200 baud)** and write down the **IP address** it prints.

### 2. Run the bridge on your Mac
1. Make sure **Python 3** is installed (`python3 --version`).
2. Open `CODE/spotify_bridge.py` and set `ESP32_IP` to the IP address from step 1.5.
3. In Terminal, run:
   ```bash
   python3 spotify_bridge.py
   ```
4. macOS may ask to let Terminal control Spotify. Click **OK**.

### 3. Assemble the case
1. Print the top, bottom and bottom cover from `CAD/`.
2. Put the display + XIAO (and the battery, if you're using one) into the case, with the screen facing out through the top.
3. Close it with the 2 M3 screws (+3 optional ones for the bottom cover).
4. Flip the power switch ON and play something on Spotify. Enjoy!

---

## Images
<img width="651" height="892" alt="Screenshot 2026-08-17 at 3 45 33 PM" src="https://github.com/user-attachments/assets/757f4e46-86bc-4055-8b97-0b2273c3e2d7" />
<img width="585" height="805" alt="Screenshot 2026-08-17 at 3 45 36 PM" src="https://github.com/user-attachments/assets/3d7dfa0e-a1f1-4d54-afc2-002c11615240" />
<img width="1166" height="836" alt="Screenshot 2026-08-17 at 3 45 38 PM" src="https://github.com/user-attachments/assets/bcc2d93a-22ce-4ba8-a099-830083dc76bb" />
<img width="1162" height="865" alt="Screenshot 2026-08-17 at 3 45 41 PM" src="https://github.com/user-attachments/assets/defd0c48-3cd7-486b-b347-0506ac881f23" />
<img width="540" height="823" alt="Screenshot 2026-08-17 at 3 45 43 PM" src="https://github.com/user-attachments/assets/25e25c56-9daa-48fe-a055-19da1c8d31ab" />
<img width="471" height="683" alt="Screenshot 2026-08-17 at 3 45 46 PM" src="https://github.com/user-attachments/assets/ec234fca-c88f-433c-bc36-b46fcc03018b" />
<img width="465" height="718" alt="Screenshot 2026-08-17 at 3 45 48 PM" src="https://github.com/user-attachments/assets/eced6a0b-f97d-43db-9876-efcd3eb5daac" />
<img width="497" height="843" alt="Screenshot 2026-08-17 at 3 45 50 PM" src="https://github.com/user-attachments/assets/c21ade54-a31c-4405-b29f-611c734d00c0" />
<img width="537" height="846" alt="Screenshot 2026-08-17 at 3 45 53 PM" src="https://github.com/user-attachments/assets/f23a5e30-6a5b-41dd-92a0-680331b85493" />
