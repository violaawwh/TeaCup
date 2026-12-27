# TeaCup · An interactive tea leaf reading cup

[中文说明](https://github.com/violaawwh/TeaCup#readme) · **[Download the English installer and 3D models](https://github.com/violaawwh/TeaCup/raw/main/TeaCup-EN.zip)**

Hold a finger on the round screen to pour virtual tea. Swirl the cup, turn it upside down, then turn it upright to watch the stars form a symbol. The board draws the water locally, so you can play without a phone or internet connection.

The ZIP includes English setup prompts, the PlatformIO source and two printable STL files. The device, readings and phone interface remain in Chinese. If you already see install.py in your folder, skip the download.

## What you need

- A [Waveshare ESP32-S3-Touch-AMOLED-1.75](https://www.waveshare.com/wiki/ESP32-S3-Touch-AMOLED-1.75) with a 466 × 466 touchscreen, 16 MB flash and 8 MB PSRAM. Check the exact model before flashing. Other variants are untested.
- A computer, a USB-C data cable and an internet connection for the first build. Stay connected to your normal network until installation finishes.
- Optional single-cell 3.7 V lithium battery with an MX1.25 2-pin connector. Check polarity against the manufacturer's documentation and check the fit before connecting it. Start with USB power. The prototype sometimes went dark on battery power. The cause is unresolved. Disconnect the battery if this happens and keep protection circuitry intact.

**Keep the electronics dry. Never fill the cup with liquid or use it for drinking.**

## Install over USB

1. Extract the entire ZIP. Install [Python 3.11](https://www.python.org/downloads/) with the Python Launcher on Windows. Back up anything you need on the board. Flashing replaces its application and partition table.
2. Connect only the target board and close any serial monitor.
3. On Windows, double-click `install.bat`. On macOS, double-click `install.command` or run `python3 install.py` from the extracted folder. On Linux, use the same command with Python venv support and serial port access.
4. The installer sets up PlatformIO in a local virtual environment and looks for the USB port. Check the board and port, then type `YES` and press Enter. Allow several minutes for the first build. Keep USB connected until flashing finishes.
5. Press RESET if the board does not start. If no port appears, try another data cable. To enter download mode, hold BOOT, press and release RESET, then release BOOT and run the installer again.

## Try a reading

Start with the screen facing up. Hold the screen until the cup is at least one-third full, then release. Swirl gently, turn the screen face down for about one second and turn it upright. Wait for the stars to settle. These timings assume the default settings.

## Optional phone controls

Join **TeaCup** using the public password `teacup466`. Stay connected when your phone reports no internet. Anyone on this hotspot can change settings without logging in. Use it in a trusted environment.

| Page | What to do |
| --- | --- |
| [Device setup](http://192.168.4.1/) | Start here for phone setup. |
| [Control panel](http://192.168.4.1/admin) | Adjust water level, upside-down hold time and reading weights. Set a weight to zero to disable a reading. Keep at least one enabled. |
| [Phone reading](https://192.168.4.1/) | Allow motion access, hold still briefly and tilt the phone to pour. After turning the cup over, tap 揭晓答案 (Reveal answer). |
| [Water preview](https://192.168.4.1/water/) | Test 加水测试 (add water), 侧看立体水面 (side view) and 校准平放 (calibrate on a level surface). The preview stays on the phone. |

### Optional HTTPS setup for iPhone

You can play on the round screen without installing a certificate. Each board generates its own certificate. Trusting a root certificate affects your entire phone. Only use a device you control.

With the board connected over USB, open a serial monitor at 115200 baud and send uppercase P. Save just the complete XML response as TeaCup.mobileconfig and transfer it to your iPhone. Check that the profile contains only your board's TeaCup Local root certificate. Install it under Settings → General → VPN & Device Management. Enable trust under General → About → Certificate Trust Settings. Remove the profile under VPN & Device Management when you finish.

## Print and assemble

Import both files in millimeters at 100% scale. Print one of each.

| File | Part | Overall dimensions |
| --- | --- | --- |
| [models/cup.stl](https://github.com/violaawwh/TeaCup/raw/main/models/cup.stl) | Flat-bottom cup | 84.71 × 64.20 × 47.19 mm |
| [models/retaining-ring.stl](https://github.com/violaawwh/TeaCup/raw/main/models/retaining-ring.stl) | Screen retaining ring | 53.40 × 53.40 × 3.92 mm |

Print the ring first to check the fit. Place the cup flat on its base and preview supports under the handle. With power disconnected, test-fit the board with the screen facing the opening. Leave room for buttons and cables. Check that the ring does not press on the glass, battery or ribbon cable before securing it. Fit may vary by printer.

## Build manually

With PlatformIO Core installed, run `pio run -d firmware` from the extracted folder to build or `pio run -d firmware -t upload` to flash. The source includes third-party license notices for the fonts and Three.js.
