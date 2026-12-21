# Robotic facial expression emulator

An animatronic head that copies your face. A camera tracks your expressions with MediaPipe's
Face Landmarker, the ten servo channels they map to drive a real 3D-printed head, and the same
servo commands move a Simulink/Simscape CAD twin on screen. Because the twin is fed the angles
that actually go to the board, and moves through the firmware's own motion model, the screen
and the head move together.

Renders of the Simscape twin in the four expression presets and a neck/eye test pose:

| neutral | happy | surprised |
|---|---|---|
| ![neutral](docs/twin_neutral.png) | ![happy](docs/twin_happy.png) | ![surprised](docs/twin_surprised.png) |

| angry | sad | look left and up |
|---|---|---|
| ![angry](docs/twin_angry.png) | ![sad](docs/twin_sad.png) | ![look left and up](docs/twin_look_left_up.png) |

## The ten channels

Every part of the pipeline speaks the same ten logical channels. Neutral is 180 on channels 1-9
and 90 on channel 10. A positive offset from neutral means: brows raise, jaw opens, eyes look up,
lids close, lip smiles, neck pan turns toward the robot's right (it mirrors you), neck tilt nods
down.

| # | Channel | # | Channel |
|---|---|---|---|
| 1 | R-Brow | 6 | R-Lid |
| 2 | L-Brow | 7 | L-Lid |
| 3 | Jaw | 8 | Lip |
| 4 | Eye-Pan | 9 | Neck-Pan |
| 5 | Eye-Tilt | 10 | Neck-Tilt |

## Pipeline

```
LAPTOP PATH
  webcam -- MediaPipe Face Landmarker -- vision_tracker.py --UDP 5005-- FaceDigitalTwin.slx
                                              |                            |        |
                                              |                       HwTx |        | ServoModel
                                              |                            v        v
                                              |                Arduino Uno --I2C-- PCA9685 -- 10 servos
                                              |                            Mechanics Explorer (CAD twin)

PHONE PATH
  phone camera -- Flutter app (MediaPipe on the phone) --Wi-Fi UDP 5005-- ESP32 --UART-- Uno --I2C-- PCA9685
                      ^    | audio + commands, UDP 5006/5007/5010/5011      |
                      +----+------------- speaker + I2S microphone <---------+
```

1. **Camera.** A webcam at 640x480, a photo of a line drawing, or the phone's front camera.
2. **MediaPipe Face Landmarker.** `face_landmarker.task` gives the 52 expression blendshapes and
   the head pose. The same model file runs on the laptop (Python) and on the phone (native
   MediaPipe in `FaceTracker.kt`).
3. **The tracker.** `vision_tracker.py` turns the landmarks into the ten channel angles: eyebrow
   raise, jaw opening, pupil position for eye pan and tilt, eyelid gap, mouth corners, plus head
   yaw and pitch for the neck. It calibrates your neutral, filters with a One-Euro filter and a
   small dead-band, detects the emotion presets, and sends one packet at 30 Hz:
   `seq,t_epoch_s,a0..a9,emo`. It never talks to the Arduino.
4. **UDP.** One local datagram port, 5005, carries the face packet from the tracker (or from the
   phone) to the model or to the ESP32. `face_udp.m` always reads the newest packet and reports
   its age, so a stalled GUI cannot build a backlog.
5. **Simulink.** `FaceDigitalTwin.slx` filters, applies presets and E-STOP, and maps the logical
   channels to servo degrees (`HwMap`). One branch goes out of the serial port (`HwTx` to
   `face_hw.m`); the other goes through `ServoModel`, a copy of the firmware's 50 Hz follower.
6. **Simscape twin.** `ServoModel` output drives 21 revolute joints on the CAD bodies in
   Mechanics Explorer. `face_pace.m` paces the simulation so the 3D view never falls behind.
7. **Arduino and PCA9685.** The Uno (`robot_head_controller.ino`) receives one `<A,d0..d9>` frame
   every 20 ms in tenths of a degree, clamps every channel to its calibrated pulse limits, and
   drives ten servos through the PCA9685 at 50 Hz. Calibration and limits live in EEPROM.
8. **ESP32 bridge.** In phone mode `esp32_bridge.ino` does the job of the Simulink mapping blocks,
   then sends the same `<A,...>` frames to the Uno over UART2 at 115200 baud. It also carries
   two-way audio: phone to robot speaker over I2S, robot microphone to phone, and it broadcasts
   `ROBOTHEAD <ip>` so the app finds it on any network.
9. **Flutter app.** `mobile/robot_head_app` runs the face tracking on the phone, sends the ten
   channels, shows telemetry and E-STOP, and handles the audio link. `lib/face_mapping.dart` is a
   line-by-line port of `vision_tracker.py`, and a test checks it agrees to 1e-9.

`phone_bridge.py` is the laptop stand-in for the ESP32: it gives the unchanged app a head on the
laptop (audio, status, E-STOP) when you want to run the twin without the ESP32.

## Hardware

**The head.** A 3D-printed animatronic head driven by ten servos: 3x MG996R (jaw and the two neck
axes) and 7x MG90S (two brows, eye pan, eye tilt, two eyelids, mouth corners).

**Electronics, laptop path**

| Part | Note |
|---|---|
| Arduino Uno | 115200 baud, `<A,...>` frames |
| PCA9685 16-channel servo driver | I2C 0x40, 50 Hz, SDA `A4`, SCL `A5` |
| 5 V 10 A supply for the servos | separate from the logic supply |
| 5 V 3 A supply for the logic | Uno, PCA9685 VCC, and the ESP32 in phone mode |

**Extra parts for the phone path** (full list, wiring and Egyptian suppliers in
[docs/phone_system.md](docs/phone_system.md)): ESP32-WROOM-32 DevKit V1, INMP441 I2S microphone,
MAX98357A I2S amplifier, a 4-8 ohm 2-3 W speaker, and a 4-channel BSS138 level shifter for the
Uno to ESP32 serial link.

## Software

| Part | Needs |
|---|---|
| Twin and hardware link | MATLAB R2024a with Simulink, Simscape Multibody, DSP System Toolbox (UDP), Instrument Control Toolbox (`serialport`) |
| Tracker and phone bridge | Python 3.12 with `requirements.txt` (OpenCV, MediaPipe 0.10.18, NumPy < 2, pyserial, matplotlib, SciPy, sounddevice) |
| Uno firmware | Arduino IDE 2.x or `arduino-cli`, `arduino:avr` core, Adafruit PWM Servo Driver library |
| ESP32 bridge | Arduino core for ESP32 3.x, board "ESP32 Dev Module" |
| Phone app | Flutter 3.x with the Android toolchain (Android Studio, SDK, `flutter doctor --android-licenses`) |

The tracker downloads the MediaPipe model `face_landmarker.task` into the project folder the first
time it needs a real face. Run it once before `run_project.ps1`, which expects the file to exist.
`run_project.ps1` looks for MATLAB on `M:\Matlab\bin\matlab.exe` and falls back to `matlab` on the
PATH; `setup_once.bat` assumes the same install path.

## Run it: laptop and webcam

```
py -3.12 -m pip install -r requirements.txt
.\setup_once.bat                  # once: firewall rule for the phone, MATLAB on the fast GPU
.\run_project.bat                 # Uno on COM5 (twin only, with a warning, if COM5 is absent)
.\run_project.bat -Com auto       # the only COM port
.\run_project.bat -Com none       # twin only, the head is not driven
```

Run `setup_once.bat` once. It adds the inbound UDP firewall rule and puts MATLAB on the
high-performance graphics card.

| Script | Camera | Audio | Real head |
|---|---|---|---|
| `run_laptop.bat` | laptop | - | no |
| `run_laptop_hw.bat` | laptop | - | Uno on USB (COM5) |
| `run_phone.bat` | phone | phone to laptop | no |
| `run_phone_hw.bat` | phone | phone to laptop | Uno on USB (COM5) |

Tracker window keys: `0`-`4` presets, `l` live tracking, `c` recalibrate neutral, `t` train your
own expressions, `e` expression-lock, `p` photo/live, `o` open another photo, `r` reload the
photo, `d` webcam mode (auto / face / drawing), `q` quit.

In the model: the `Preset` block takes `-1` for live UDP and `0..4` for
neutral/happy/surprised/angry/sad. `EStop = 1` puts every channel back to neutral. `HW Enable = 0`
stops sending to the head. Stopping the simulation centres every servo and closes the port.
The `Packet age ms` block shows the vision-to-model delay.

Only one program may own the COM port, so close MATLAB (or any other serial tool) before starting
a new run, and stop the simulation before you close MATLAB.

## Run it: phone and ESP32, no laptop

1. Flash the ESP32: open `firmware/esp32_bridge/esp32_bridge.ino`, board "ESP32 Dev Module", and
   upload, or
   `arduino-cli compile --fqbn esp32:esp32:esp32 firmware/esp32_bridge` then
   `arduino-cli upload --fqbn esp32:esp32:esp32 -p COMx firmware/esp32_bridge`.
   Change `AP_PASS` before you rely on it, or set `STA_SSID`/`STA_PASS` to join a home router.
2. Flash the Uno once with `firmware/robot_head_controller/robot_head_controller.ino`
   (`--fqbn arduino:avr:uno`). In phone mode unplug the Uno's USB cable: the USB chip and the
   ESP32 share D0/D1.
3. Build the app:
   ```
   cd mobile/robot_head_app
   flutter run --release
   ```
4. Join the phone to Wi-Fi `RobotHead` (password `robothead123`), open the app, hold a relaxed
   face for about 1.5 s to calibrate, then move.

Wiring, the pin-by-pin tables, the power plan, servo limits and the parts list are in
[docs/phone_system.md](docs/phone_system.md). `flutter test` runs the mapping and protocol tests.

## Run it: phone with the laptop twin

Connect the laptop to the same Wi-Fi, start only the twin with
`.\run_project.bat -Com none -NoTracker`, then enter the laptop's IP as **Laptop twin IP** in the
app's settings. The ESP32 drives the head and the twin follows the same packets. With `-Bridge`
(used by `run_phone*.bat`) `phone_bridge.py` runs on the laptop instead of the ESP32, so leave
**Laptop twin IP** empty and the app finds the laptop as the robot head.

## Twin kinematics (from the CAD, mm, face toward -Y, robot's right = -X)

| Channel | Joint(s) | Pivot |
|---|---|---|
| NeckPan / NeckTilt | Z at (-0.3, 23) / X at y 26, z -53 | 2-axis neck |
| Jaw | X at y -50, z -28 | jaw hinge |
| EyePan / EyeTilt | Z then X through each eyeball centre (+-31, -97, 30) | both eyes together |
| R-Lid / L-Lid | X through the eyeball centre | |
| R-Brow / L-Brow | parallelogram: crank at (y -55.6, z 78.6), coupler at (y -95.6), idler at (y -64.6, z 59.5) | brow keeps its angle |
| Lip | gear-driven gripper: gears at (-+10.5, -55), parallel arms at (-+4.5, -75.5) | mouth corners keep their angle |

Each servo is assumed to drive its part 1:1 (`TW.GAIN`). `TW.LIM` keeps the twin inside the range
the parts can physically reach. Pushrods and eye linkages are drawn fixed.

## Calibration: make the head match the twin

The CAD pose is the twin's neutral, so each servo's centre must put its part in that pose. Use the
Arduino Serial Monitor (115200 baud) with the firmware commands:

1. `<C,ch,us>`: move channel `ch` to the pulse `us` (700..2300) until the part sits as in
   `docs/twin_neutral.png`.
2. `<I,ch,1>`: if a part moves the opposite way to the twin, invert that channel. Or flip the sign
   in `face_config.m` to `HW.SIGN`, then rebuild.
3. `<L,ch,lo,hi>`: set the mechanical limits of that channel, with the head assembled.
4. `<W>`: save to EEPROM. `<P>` prints the calibration.

## Responsiveness (measured)

| Stage | Before | Now |
|---|---|---|
| Tracker | 15 packets/s, 30 ms per frame | 30 packets/s, about 17 ms per frame |
| Tracker filter (One-Euro) | ~67 ms behind a fast move | ~33 ms; a 2 degree dead-band keeps a still face steady |
| UDP into Simulink | DSP block, one queued packet per step (backlog could grow) | `face_udp.m` always takes the newest packet; packet age median 12 ms (block "Packet age ms") |
| Simulink smoothing | 4-10 Hz | 12-18 Hz |
| Serial | 25 Hz, 10 `<M>` commands in whole degrees | 50 Hz, one `<A,...>` frame in 0.1 degree (FW2 firmware) |
| Firmware follower | 25-45 rad/s, 135 deg/s cap | 60-110 rad/s, 450 deg/s cap |
| Mechanics Explorer on screen | 0.3 s growing to ~1 s behind (Explorer replays at 1x, Simulink pacing caught up in bursts) | 65-110 ms to first motion, steady (`face_pace.m` never catches up) |
| 3D view | ~100k triangles | ~33k (big bodies simplified) |
| Move to servos at 90% | ~280 ms | ~80 ms (chain simulation) |

The twin's `ServoModel` uses the same firmware numbers (`face_config.m` to `FW`), so the screen and
the head stay in step. If the head ever twitches, lower `FW.RESPONSE` (and set the same values in
the firmware), or raise `DEADBAND` in `vision_tracker.py`.

## Folders

| Path | What is in it |
|---|---|
| `FaceDigitalTwin.slx` | The Simulink model: UDP in, filtering, presets, hardware map, serial out, twin |
| `face_config.m` | Every shared number: presets, filter, hardware mapping, firmware motion, twin joint directions and limits. Run `build_face_model` after editing it. |
| `build_face_model.m` | Builds `FaceDigitalTwin.slx` (v4) from `face_config.m` and the CAD bodies |
| `face_udp.m` | Newest-packet UDP receiver used by the model (no backlog, reports packet age) |
| `face_hw.m` | Serial link to the Uno (`<A,...>` or `<M,ch,deg>`), called by the model |
| `face_pace.m` | Real-time pacing without catch-up bursts (keeps Mechanics Explorer live) |
| `render_twin_pose.m` | Pictures of the Simscape twin in any pose (writes `docs/twin_*.png`) |
| `vision_tracker.py` | Camera or photo to ten servo angles, UDP 5005. MediaPipe Face Landmarker, One-Euro filter, presets, training |
| `udp_test_sender.py` | Fake tracker packets, so the model can be tested without a camera |
| `phone_bridge.py` | Laptop stand-in for the ESP32: audio, status and E-STOP for the unchanged app |
| `requirements.txt` | Python packages for the tracker and the bridge |
| `run_project.ps1` | Starts MATLAB and the tracker (or the phone bridge) with the right settings |
| `run_*.bat`, `setup_once.bat` | One script per case, plus the one-time Windows setup |
| `test_twin.m` | Offline test: all presets, mock serial, joint directions |
| `test_live.m` | Real-time UDP test: `test_live` (test sender) or `test_live('tracker')` (webcam) |
| `test_hardware.m` | `test_hardware('COM5')`: firmware handshake, then presets 0..4 on the real head |
| `firmware/robot_head_controller/` | Uno + PCA9685 firmware (FW2: `<A,...>` 50 Hz frames, EEPROM calibration) |
| `firmware/esp32_bridge/` | ESP32 Wi-Fi, servo mapping and two-way audio bridge |
| `mobile/robot_head_app/` | Flutter app: tracking, presets, E-STOP, telemetry, audio |
| `cad/parts/` | 137 STL parts split out of the CAD assembly, in assembly coordinates |
| `cad/bodies/` | 30 STL bodies (one per moving visual) and `bodies.json`, read by the model |
| `cad/step_to_parts.py`, `cad/build_bodies.py` | STEP to one STL per part to one STL per moving body |
| `docs/` | Twin renders and `phone_system.md` (ESP32 wiring, bring-up, parts list) |

## Tests

```
matlab -batch "test_twin"     % offline: presets, serial frames == twin input, joint directions
matlab -batch "test_live"     % real-time UDP -> model -> serial (mock), needs Python 3.12
matlab -batch "test_live('tracker',20)"   % same with the real vision tracker on the webcam
py -3.12 vision_tracker.py --headless --duration 15 --port 5999   % tracker benchmark
py -3.12 udp_test_sender.py   % sweep every channel for 10 s, no camera
cd mobile/robot_head_app && flutter test   % blendshape-to-angle mapping and protocol
```

In MATLAB (with the Uno on COM5 and servo power on): `test_hardware('COM5')`.

## CAD credit

The head geometry comes from Hayley Bloch's animatronic robot head, licensed CC BY-SA 4.0. The
source STEP (`cad/fully-assembled-head.step`) is too large for this repository; get it from the
original author. `cad/parts` and `cad/bodies` are the STLs derived from it and are included.
