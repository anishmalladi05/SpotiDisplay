# SpotiDisplay

A small, portable round touchscreen that controls Spotify on my Mac. It shows the current song, artist and progress, and has on-screen controls for play/pause, next, previous and rewind 10 seconds.

I built it so I could control music at my desk without picking up my phone, in something small enough to carry around.

**Note:** this only works with the Spotify desktop app on macOS. A Python script on the Mac reads Spotify through AppleScript and talks to the display over Wi-Fi.

## How it works

```mermaid
flowchart LR
    S[Spotify app on Mac] <-->|AppleScript| P[spotify_bridge.py]
    P <-->|Wi-Fi / HTTP| E[XIAO ESP32-S3 web server]
    E --> D[1.28 in round touch display]
    D -->|touch input| E
```

## Bill of Materials

| Item | Qty | Source | Price (USD) |
|------|-----|--------|-------------|
| Seeed Studio XIAO ESP32-S3 (includes Wi-Fi antenna) | 1 | [Seeed Studio](https://www.seeedstudio.com/XIAO-ESP32S3-p-5627.html) | $8 |
| Seeed Studio 1.28" Round Touch Display for XIAO | 1 | [Seeed Studio](https://www.seeedstudio.com/1-28-Round-Touch-Display-for-Seeed-Studio-XIAO-ESP32.html) | $18 |
| 3.7 V 1000 mAh LiPo with JST 1.25 (PH1.25) connector (optional, for wireless use) | 1 | [Amazon](https://www.amazon.com/dp/B0DPZVBKMY) | $8 |
| M3 x 16 mm socket head cap screws (plus 3 optional) | 2 | [McMaster-Carr](https://www.mcmaster.com/products/socket-head-screws/) | $5 |
| **Total** | | | **$39 with battery, $31 without** |

Tool used: Bambu Lab A1 mini and filament ([link](https://us.store.bambulab.com/products/a1-mini)). The BOM is also in [`BOM.csv`](BOM.csv).

## Wiring

No soldering or jumper wires are needed. Everything plugs together.

| Part | Plugs into | Notes |
|------|------------|-------|
| XIAO ESP32-S3 | Female headers on the back of the Round Display | Use the orientation shown in Seeed's [Round Display getting started guide](https://wiki.seeedstudio.com/get_start_round_display/). |
| Wi-Fi antenna | U.FL connector on the XIAO ESP32-S3 | Press straight down until it clicks. |
| LiPo battery | 2-pin JST 1.25 battery connector on the back of the Round Display | Red to +, black to -. |
| Power switch | On the Round Display | ON powers the display and XIAO from the battery; OFF shuts everything off. |

The battery charges through the XIAO's USB-C port using the charge chip on the Round Display.

### Pins used by the display (through the header)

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

Original diagram:

<img width="805" height="415" alt="Screenshot 2026-08-17 at 3 57 43 PM" src="https://github.com/user-attachments/assets/ad48c135-7e59-4ee0-a673-b7751bee2fee" />

## Files

- `CAD/` - STEP and STL for the top, bottom and bottom cover
- `CODE/SpotiDisplay_Code_Final.ino` - ESP32-S3 sketch
- `CODE/driver.h` - display configuration for Seeed_GFX
- `CODE/spotify_bridge.py` - script that runs on the Mac

## Setup

### 1. Flash the display

1. In the Arduino IDE, install the esp32 boards package and select **XIAO_ESP32S3**.
2. Install the Seeed_Arduino_RoundDisplay and GFX Library for Arduino libraries.
3. Open `CODE/SpotiDisplay_Code_Final.ino`, keeping `driver.h` in the same folder.
4. Replace `WIFI_NAME` and `WIFI_PASSWORD` with your network.
5. Upload, open the Serial Monitor at 115200 baud and note the IP address it prints.

### 2. Run the bridge on the Mac

1. Make sure Python 3 is installed (`python3 --version`).
2. In `CODE/spotify_bridge.py`, set `ESP32_IP` to the address from step 1.
3. Run it from Terminal:
   ```bash
   python3 spotify_bridge.py
   ```
4. If macOS asks to let Terminal control Spotify, allow it.

### 3. Assemble the case

1. Print the top, bottom and bottom cover.
2. Place the display, XIAO and battery (if used) in the case with the screen facing out.
3. Close it with the two M3 screws, plus three optional screws for the bottom cover.
4. Switch it on and start playing something in Spotify.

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
