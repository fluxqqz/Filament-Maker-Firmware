# MOUNTOYA filament-maker controller

Arduino firmware for a dual-core ESP32 with thermistor/PID heater control,
stepper drive, a 20×4 I²C LCD, rotary encoder, web dashboard and ElegantOTA.

## Build

Build-tested with **ESP32-S3 Dev Module**, Arduino-ESP32 **3.3.10**,
ElegantOTA **3.1.7**, and LiquidCrystal_I2C **2.0.0** by Martin Kubovčík / Frank
de Brabander. Use the core and libraries already installed in your Arduino
sketchbook. The source requires two CPU cores; select the actual board and wiring
before uploading.

1. Copy `secrets.example.h` to `secrets.h` and set `WEB_USERNAME` /
   `WEB_PASSWORD` (the dashboard and OTA login) and the device's hotspot
   password; it can also hold initial router credentials. `secrets.h` is ignored
   by Git. Router Wi-Fi can also be configured from the LCD after flashing, and
   saved LCD settings take precedence over these initial credentials.
2. Open `filament_maker.ino` in Arduino IDE and select **ESP32S3 Dev Module**.
   With Arduino CLI on PATH, the equivalent build is:

   ```sh
   arduino-cli compile --fqbn esp32:esp32:esp32s3 .
   ```

   If CLI cannot find libraries that work in the IDE, pass the IDE's
   `arduino-cli.yaml` using `--config-file`, or point `--libraries` at the IDE's
   sketchbook `libraries` folder. This reuses the existing installation.
   Arduino-ESP32 2.x uses different LEDC APIs and is not supported by this sketch.
3. Select the board's actual flash/partition settings and serial port to upload.
   Keep an OTA-capable partition layout if using ElegantOTA at `/update`.

## Wiring

| Component | GPIO / configuration |
|---|---|
| Thermistor ADC | 2; 100 kΩ NTC, beta 3950, 10 kΩ series resistor |
| BTS7960 heater | enable 7, RPWM 6, LPWM 5 |
| Puller stepper (stepper 1) | STEP 36, DIR 35; 3200 pulses/motor revolution |
| Cutter stepper (stepper 2) | STEP 47, DIR 21 (fixed forward); 3200 pulses/motor revolution; RPM is motor RPM, no gear ratio |
| Output-wheel reduction | 25 motor turns per wheel turn |
| LCD | SDA 8, SCL 9; I²C address `0x27`, 20×4 |
| Rotary encoder | CLK 14, DT 13, switch 12 |

Thermistor constants, microstepping and gearing live at the top of the sketch;
match them to the installed hardware and calibrate temperature/speed on-device.
To fit the thermistor constants against a reference thermometer, use the separate
sketch in [`thermistor_calibration/`](thermistor_calibration/README.md).

## Operation

- Open `http://filament-maker.local` on the LAN, or join `Filament-Maker-AP`
  and open `http://192.168.1.1`.
- The browser asks for the `WEB_USERNAME` / `WEB_PASSWORD` login on every page,
  including OTA at `/update`. Machine and Wi-Fi commands are also refused unless
  they carry the dashboard's `X-Mountoya: 1` header and come from the device's
  own origin, so another website open in the same browser cannot drive the
  machine with the cached login. The login travels over plain HTTP: keep the
  device on a trusted network.
- Setpoints use **0–180°C** and output-wheel speed uses **0.1–60 RPM** through
  the web and serial interfaces. Invalid web/serial numeric commands
  are rejected; invalid saved settings fall back to defaults at startup.
- The dashboard follows the material path: **Cutter** (stepper 2) → **Hot end**
  (heating stages 1 and 2) → **Puller** (stepper 1, stage 3). Each runs on its own;
  starting or stopping the puller does not change the active heating stage, and
  stages do not advance automatically. One exception: after **Stage 2** starts, the
  puller starts once on its own when the block is within 4 °C of the Stage 2
  setpoint. Starting or stopping the puller yourself before then cancels this, and
  once it is running you stop it the usual way (it won't restart until Stage 2 is
  started again).
- Web **Stop All** sends one `POST /stopall`, which disables both outputs under
  the state mutex before acknowledging. Failed/timed-out requests remain marked
  **STOP UNCONFIRMED** and can be retried.
- The dashboard polls every 500 ms. Displayed wheel RPM is calculated from the
  commanded pulse rate, not measured by a speed sensor.
- Sensor-range, overtemperature and heating-rise faults latch the heater off.
  Reset using the dashboard, a long encoder press, or serial `R` after the
  temperature returns to the safe range. Reset does not start the heater.
- The runaway check trips when the block stays more than 15 °C above the
  setpoint for 10 s without cooling at least 1 °C. Switching to a lower stage
  (Stage 2 to Stage 1) cools passively and does not trip it. Tune
  `RUNAWAY_BAND_C`, `RUNAWAY_WINDOW_MS` and `RUNAWAY_MIN_DROP_C` at the top of
  the sketch if the hot end cools more slowly.

### LCD status and runtime

The 20×4 main screen shows current/target temperature, commanded cutter motor
RPM and puller wheel RPM (each zero when stopped), the current run timer, and the connected Wi-Fi network:

```text
TEMP:215.3/220.0C
CUT:8.0 PULL:15.0
RUNTIME 00:12:34
WiFi: Network-B
```

Runtime begins when the puller starts, freezes when it stops, and resets on the
next start or reboot. Repeated ON commands and RPM changes do not reset it.
Click the encoder to open the menu; thermal faults override every LCD screen.
The bottom row reports the currently connected router's SSID, rather than the
saved credentials. It shows `WiFi: Not connected` while disconnected. Names
longer than 14 characters scroll within that row, with a fresh pause when the
network changes; the temperature, RPM and runtime rows stay in place.

### Control menu

The seven menu items are:

1. Start/Stop Stage 1, with its configured temperature
2. Start/Stop Stage 2, with its configured temperature
3. Start/Stop Cutter
4. Start/Stop Puller
5. STOP ALL
6. IP Address
7. Wi-Fi Setup

Rotate to move the `>` cursor and click to activate the selected item. The four
visible rows scroll one line at a time as the cursor reaches the screen edge,
without wrapping at the first/last item or clearing the display during movement.
Adjust temperature targets and RPM through the web dashboard or serial commands.

After **15 seconds without input**, the Control Menu returns to Main Status.
Rotating, pressing or clicking the encoder restarts the timer. Holding the button
for about **0.8 seconds** returns to Main Status immediately. Wi-Fi network,
password and connection screens are exempt from the menu inactivity timeout;
returning from Wi-Fi setup starts a fresh 15-second menu timer.

### Wi-Fi setup with the encoder

1. Open the menu and select **Wi-Fi Setup**. Scanning is asynchronous; heating
   and motor control continue normally. The current LAN connection is temporarily
   disconnected for scanning; the device hotspot remains available.
2. Rotate to browse visible **2.4 GHz** networks, then click to select one.
   Duplicate SSID/security entries are combined and sorted by signal strength.
   Long names scroll when selected; non-ASCII names display `?` characters while
   preserving the actual SSID for connection. Select **Scan again** to refresh.
3. For secured networks, rotate through letters, digits, spaces and symbols;
   click to append the displayed character. Entered characters are masked.
   Rotate backwards from the first `a` to reach **CANCEL**, **DELETE**, and
   **CONNECT**. Click the desired action. Hold the button to exit without saving.
4. **CONNECT** accepts an 8–63-character passphrase or a 64-character hexadecimal
   PSK. Open networks connect without a password. WPA/WPA2/WPA3 personal modes
   are supported; enterprise authentication and hidden-SSID entry are not provided.
5. The screen shows connection progress, then the IP address on success.
   Credentials are saved as one NVS record only after a successful connection
   and reused after reboot. Once **Saving Wi-Fi...** starts, that verified save
   finishes even if you exit the screen. Flash writes occur outside the control
   mutex.

Scans time out after 15 seconds and connections after 20 seconds. Failed or
canceled attempts preserve the previous credentials and restore their connection
when available. Click after a connection failure to edit/retry the password, or
hold to exit. Passwords are not sent to the dashboard or printed to Serial.

Serial runs at **115200 baud**, one command per line:

| Command | Action |
|---|---|
| `T210` | Set active target temperature |
| `S15` | Set puller output-wheel RPM |
| `P19`, `I0.45`, `D1.5` | Set a finite, non-negative PID gain |
| `1`, `2`, `3` | Start Stage 1, Stage 2, or the puller |
| `!1`, `!2`, `!3` | Stop Stage 1, Stage 2, or the puller |
| `s`, `f`, `d` | Start puller, stop puller, reverse puller direction |
| `R` / `reset` | Reset PID / clear a safe thermal fault |
| `m`, `v1`, `v0` | Toggle / enable / disable logging |
| `e`, `E` | Encoder snapshot / five-second diagnostic |

## Checks

With Node.js 18 or newer:

```sh
node --test dashboard.test.cjs
```

These tests run the actual embedded dashboard JavaScript against a fake DOM and
network. They cover status failures, edit/save races, numeric limits and Stop All
acknowledgement/failure/retry.

The firmware host check includes the actual sketch with simulated Arduino
hardware. With a C++17 compiler, run:

```sh
c++ -std=c++17 tests/firmware_test.cpp -o /tmp/filament-firmware-test
/tmp/filament-firmware-test
```

Or from a Windows **Developer Command Prompt for Visual Studio**:

```bat
cl /nologo /std:c++17 /EHsc tests\firmware_test.cpp /Fe:"%TEMP%\filament-firmware-test.exe" /Fo:"%TEMP%\filament-firmware-test.obj"
"%TEMP%\filament-firmware-test.exe"
```

It checks runtime start/stop/rollover, LCD output and live-SSID scrolling, all seven
menu actions, one-line scrolling and boundaries, menu inactivity/interaction/rollover, Wi-Fi timeout
exemption and return navigation, password editing, scan results, connection
timeout/cancel/retry, credential saving/reload and fault priority.
The Arduino build checks real-library compatibility. Physical encoder feel,
Wi-Fi association, PWM timing, sensor calibration and shutdown behavior still
require a bench check on the actual controller.

### LCD preview

`tests/lcd_preview.cpp` runs the sketch's own LCD code through the status, menu,
Wi-Fi setup and fault screens and writes them to a standalone HTML page:

```sh
c++ -std=c++17 tests/lcd_preview.cpp -o /tmp/lcd-preview
/tmp/lcd-preview lcd-preview.html
```

### Dashboard preview

`tests/dashboard_preview.cjs` wraps the page from `dashboard.h` with a simulated
device (heater model, cutter, puller, fault and Wi-Fi drop buttons) so the
dashboard can be tried in a browser without hardware:

```sh
node tests/dashboard_preview.cjs dashboard-preview.html
```
