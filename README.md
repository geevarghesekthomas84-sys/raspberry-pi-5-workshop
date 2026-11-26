<div align="center">

<img src="images/loading.jpg" alt="Pi 5 Workshop loading screen: a drawing of the Raspberry Pi 5 whose traces light up as the simulator loads" width="420">

# Pi 5 Workshop

### A Raspberry Pi 5 simulator in your browser. Wire real parts to a 3D Pi, run real Python, and build 9 projects in 50 interactive lessons.

<a href="https://rpi5.itgg.space"><img src="https://img.shields.io/badge/%E2%96%B6%20Open%20the%20simulator-rpi5.itgg.space-c51a4a?style=for-the-badge" alt="Open the simulator at rpi5.itgg.space"></a>

<img src="https://img.shields.io/badge/lessons-50-1f1d24?style=flat-square" alt="50 lessons">
<img src="https://img.shields.io/badge/projects-9-1f1d24?style=flat-square" alt="9 projects">
<img src="https://img.shields.io/badge/3D%20parts-35-1f1d24?style=flat-square" alt="35 3D parts">
<img src="https://img.shields.io/badge/Python%203-gpiozero-3776ab?style=flat-square&logo=python&logoColor=white" alt="Python 3 with gpiozero">
<img src="https://img.shields.io/badge/three.js-WebGL-000000?style=flat-square&logo=threedotjs&logoColor=white" alt="three.js">
<img src="https://img.shields.io/badge/models-Blender-e87d0d?style=flat-square&logo=blender&logoColor=white" alt="Blender models">
<img src="https://img.shields.io/badge/install-nothing-2e8b57?style=flat-square" alt="Nothing to install">

<br><br>

<img src="images/hero.jpg" alt="The Pi 5 Workshop: lesson 25, the Space Dodger game console, running on the 3D Raspberry Pi 5" width="100%">

</div>

> [!NOTE]
> **Unofficial educational project.** Not affiliated with, sponsored by or endorsed by Raspberry Pi Ltd. Raspberry Pi is a trademark of Raspberry Pi Ltd.
> This repository is a **project showcase**: screenshots and information only. The application's source code is not published here.

<p align="center">
  <a href="#-what-it-is">What it is</a> ·
  <a href="#-screenshots">Screenshots</a> ·
  <a href="#-the-9-projects">Projects</a> ·
  <a href="#-under-the-hood">Under the hood</a> ·
  <a href="#-all-50-lessons">All lessons</a>
</p>

## ✦ What it is

The Pi 5 Workshop teaches the Raspberry Pi 5 by doing. Every lesson puts a real circuit on a 3D Pi 5 and runs the lesson's Python program in the page. LEDs light, motors turn, the robot drives and the screens show what the program draws. There's nothing to install and no hardware to buy.

<table>
<tr>
<td width="50%" valign="top">

**🔌 Wire real parts to a 3D Pi 5**<br>
35 modelled parts, from LEDs and buttons to a robot car, an AI HAT+ and an M.2 NVMe SSD. Each build is laid out on an 830-point breadboard and wired from the 40-pin header with Dupont jumpers.

</td>
<td width="50%" valign="top">

**🐍 Run real Python in the browser**<br>
A Python 3 interpreter runs in the page with gpiozero, lgpio, smbus2, luma.oled, RPLCD, picamera2, Flask, requests and paho-mqtt. Edit the code, press Run and watch the circuit respond.

</td>
</tr>
<tr>
<td valign="top">

**🖐️ Touch the circuit**<br>
Drag a sensor to change its value: the potentiometer, light, soil moisture, rain, wind, temperature or distance. Tap buttons and switches, steer the joystick, move the robot or the obstacle, and pull a wire to see what breaks.

</td>
<td valign="top">

**🧪 Lab, wiring and schematic for every lesson**<br>
A step-by-step build list with real breadboard holes and header pins, a generated schematic, a live 40-pin header panel, a Lab tab with inputs and readouts, a quiz, and a goal that's checked while the program runs.

</td>
</tr>
<tr>
<td valign="top">

**💻 Bash lessons too**<br>
`pinctrl`, `gpioset`, `vcgencmd`, `i2cdetect`, `ufw` and `rpi-eeprom` run in a simulated shell for the system and networking lessons.

</td>
<td valign="top">

**🌍 Works everywhere**<br>
Desktop, tablet and phone layouts, with the interface in English, Malayalam, Hindi and Arabic (right to left). Buzzers play real tones and NeoPixels animate in colour.

</td>
</tr>
</table>

## 📸 Screenshots

<table>
<tr>
<td width="50%"><img src="images/robot.jpg" alt="Robot car on its arena: the ultrasonic sensor's beam finds the blue obstacle block"></td>
<td width="50%"><img src="images/weather.jpg" alt="Weather station: BME280, tipping-bucket rain gauge, cup anemometer and an OLED readout"></td>
</tr>
<tr>
<td><b>Robot car</b>: obstacle avoidance on the arena. The sonar beam turns red when the block is close.</td>
<td><b>Weather station</b>: BME280, rain gauge, anemometer and OLED, with live values on the labels.</td>
</tr>
<tr>
<td><img src="images/ai-camera.jpg" alt="AI security camera: Camera Module 3 and AI HAT+ detecting a person"></td>
<td><img src="images/garden.jpg" alt="Smart garden: grow light switched by a light sensor"></td>
</tr>
<tr>
<td><b>AI security camera</b>: Camera Module 3 and the AI HAT+ spot a person walking past.</td>
<td><b>Smart garden</b>: a grow light that switches on when the light sensor reads dark.</td>
</tr>
<tr>
<td><img src="images/nas.jpg" alt="Close-up of the M.2 HAT+ with an NVMe SSD and the Active Cooler under it"></td>
<td><img src="images/desk.jpg" alt="Desk dashboard: rotary encoder, buzzer and NeoPixel stick"></td>
</tr>
<tr>
<td><b>NAS and media server</b>: the M.2 HAT+ with its NVMe SSD, and the SoC temperature under load.</td>
<td><b>Desk dashboard</b>: a focus timer with a rotary encoder, buzzer and NeoPixel stick.</td>
</tr>
</table>

<table>
<tr>
<td width="50%"><img src="images/lab.jpg" alt="The Lab tab: soil moisture input and the pump relay"></td>
<td width="50%"><img src="images/wiring.jpg" alt="The Wiring tab: the pin table and the build steps"></td>
</tr>
<tr>
<td><b>Lab tab</b>: change the inputs and watch the readouts while the program runs.</td>
<td><b>Wiring tab</b>: the pin table and every step of the build.</td>
</tr>
<tr>
<td colspan="2"><img src="images/schematic.jpg" alt="The generated schematic next to the 3D build and the running Python program"></td>
</tr>
<tr>
<td colspan="2" align="center"><b>Generated schematic</b>, the 3D build, the live header panel and the running program, all in one view.</td>
</tr>
</table>

<table>
<tr>
<td width="30%" align="center"><img src="images/phone.jpg" alt="The Pi 5 Workshop on a phone" width="260"></td>
<td width="70%" valign="middle">

### 📱 On a phone

The same lessons work on a phone. The 3D view, labels and controls are laid out in one column, and you can drag the parts with a finger.

</td>
</tr>
</table>

## 🧩 The 9 projects

Start with 5 lessons on the board, the header and Python. Then build 9 projects of 5 lessons each. Each project ends with a **Build** lesson that puts the whole thing together.

| # | Project | What you build with |
|:-:|---|---|
| 1 | **Smart home hub** | Relay and 12 V lamp, PIR motion sensor, door reed switch, buzzer, MQTT dashboard |
| 2 | **AI security camera** | Camera Module 3, AI HAT+ object detection, PIR, webhooks and a live page |
| 3 | **Weather station** | BME280, tipping-bucket rain gauge, cup anemometer, OLED, CSV log |
| 4 | **Retro game console** | Joystick through an MCP3008 ADC, arcade buttons, OLED games, buzzer sound, NeoPixels |
| 5 | **Robot car** | Two motors on an H-bridge, HC-SR04 sonar, line sensors, an arena with a track and an obstacle |
| 6 | **Smart garden** | Capacitive soil probe, relay-driven pump, light sensor and grow light |
| 7 | **Network and security box** | Pi-hole, WireGuard, firewall and SSH hardening, a network monitor with an RGB LED |
| 8 | **NAS and media server** | M.2 HAT+ with an NVMe SSD, Samba, rsync and cron backups, Active Cooler and fan curve |
| 9 | **Desk dashboard** | 16×2 LCD, NeoPixel stick, rotary encoder, buzzer |

<p align="center"><img src="images/lessons.jpg" alt="Thumbnails of all 50 lessons, grouped by project" width="100%"></p>

## 🔧 Under the hood

| | |
|---|---|
| **3D board** | Built from Raspberry Pi Ltd's published STEP model of the Pi 5 (MIT licence). It was meshed and split into 25 named parts in Blender, with the micro-HDMI sockets added from the official mechanical drawing. |
| **3D parts** | 35 parts modelled in Blender from scripts, at real dimensions with their pins in the right places. Moving pieces such as servo horns, wheels, knobs, screens and pixels are animated by the circuit. |
| **Python** | An async Python 3 interpreter written for the page. It supports functions, closures, decorators, `try`/`except`, `with`, comprehensions and f-strings. Stopping raises `KeyboardInterrupt` inside the program, so clean-up code runs. |
| **Libraries** | gpiozero (LED, PWMLED, RGBLED, Buzzer, TonalBuzzer, Servo, Motor, Robot, Button, MotionSensor, LineSensor, DistanceSensor, MCP3008, RotaryEncoder, CPUTemperature and more), lgpio, smbus2, bme280, luma.oled, RPLCD, pi5neo, picamera2, Flask, requests, paho-mqtt. `RPi.GPIO` fails the way it does on a real Pi 5. |
| **Virtual Pi** | Pin modes, levels, PWM, pulls, I²C devices, a thermal model with the official fan curve, and simulated network services. Everything stays inside the page. |
| **Checked** | All 50 lessons run headless in tests, with each goal reached. Layout audits check that parts and labels don't overlap, on desktop and on phones. |

## 📚 All 50 lessons

Each link opens the lesson directly in the simulator.

<details>
<summary><b>Start here</b> · lessons 1–5</summary>

- [1. Tour of the Raspberry Pi 5](https://rpi5.itgg.space/lessons/l01-tour-of-the-raspberry-pi-5/)
- [2. The 40-pin header and pinctrl](https://rpi5.itgg.space/lessons/l02-the-40-pin-header-and-pinctrl/)
- [3. Blink an LED](https://rpi5.itgg.space/lessons/l03-blink-an-led/)
- [4. Buttons and events](https://rpi5.itgg.space/lessons/l04-buttons-and-events/)
- [5. Python on the Pi: functions and loops](https://rpi5.itgg.space/lessons/l05-python-on-the-pi-functions-and-loops/)

</details>

<details>
<summary><b>Smart home hub</b> · lessons 6–10</summary>

- [6. Relay-controlled lamp](https://rpi5.itgg.space/lessons/l06-relay-controlled-lamp/)
- [7. Motion-activated light](https://rpi5.itgg.space/lessons/l07-motion-activated-light/)
- [8. Door sensor with alerts](https://rpi5.itgg.space/lessons/l08-door-sensor-with-alerts/)
- [9. MQTT control from a dashboard](https://rpi5.itgg.space/lessons/l09-mqtt-control-from-a-dashboard/)
- [10. Build: smart home hub](https://rpi5.itgg.space/lessons/l10-build-smart-home-hub/)

</details>

<details>
<summary><b>AI security camera</b> · lessons 11–15</summary>

- [11. Camera stills and time-lapse](https://rpi5.itgg.space/lessons/l11-camera-stills-and-time-lapse/)
- [12. Motion-triggered capture](https://rpi5.itgg.space/lessons/l12-motion-triggered-capture/)
- [13. Object detection with the AI HAT+](https://rpi5.itgg.space/lessons/l13-object-detection-with-the-ai-hat/)
- [14. Smart alerts: webhook and MQTT](https://rpi5.itgg.space/lessons/l14-smart-alerts-webhook-and-mqtt/)
- [15. Build: AI camera with a live page](https://rpi5.itgg.space/lessons/l15-build-ai-camera-with-a-live-page/)

</details>

<details>
<summary><b>Weather station</b> · lessons 16–20</summary>

- [16. Temperature, humidity and pressure](https://rpi5.itgg.space/lessons/l16-temperature-humidity-and-pressure/)
- [17. Rain gauge: counting pulses](https://rpi5.itgg.space/lessons/l17-rain-gauge-counting-pulses/)
- [18. Wind speed from the anemometer](https://rpi5.itgg.space/lessons/l18-wind-speed-from-the-anemometer/)
- [19. OLED readout and CSV log](https://rpi5.itgg.space/lessons/l19-oled-readout-and-csv-log/)
- [20. Build: connected weather station](https://rpi5.itgg.space/lessons/l20-build-connected-weather-station/)

</details>

<details>
<summary><b>Retro game console</b> · lessons 21–25</summary>

- [21. Joystick and arcade buttons](https://rpi5.itgg.space/lessons/l21-joystick-and-arcade-buttons/)
- [22. Animation on the OLED](https://rpi5.itgg.space/lessons/l22-animation-on-the-oled/)
- [23. Sound effects](https://rpi5.itgg.space/lessons/l23-sound-effects/)
- [24. Snake](https://rpi5.itgg.space/lessons/l24-snake/)
- [25. Build: Space Dodger console](https://rpi5.itgg.space/lessons/l25-build-space-dodger-console/)

</details>

<details>
<summary><b>Robot car</b> · lessons 26–30</summary>

- [26. DC motors and an H-bridge](https://rpi5.itgg.space/lessons/l26-dc-motors-and-an-h-bridge/)
- [27. Steering and speed](https://rpi5.itgg.space/lessons/l27-steering-and-speed/)
- [28. Obstacle avoidance](https://rpi5.itgg.space/lessons/l28-obstacle-avoidance/)
- [29. Line following](https://rpi5.itgg.space/lessons/l29-line-following/)
- [30. Build: web-remote robot with autopilot](https://rpi5.itgg.space/lessons/l30-build-web-remote-robot-with-autopilot/)

</details>

<details>
<summary><b>Smart garden</b> · lessons 31–35</summary>

- [31. Soil moisture sensor](https://rpi5.itgg.space/lessons/l31-soil-moisture-sensor/)
- [32. Pump control through a relay](https://rpi5.itgg.space/lessons/l32-pump-control-through-a-relay/)
- [33. Grow light with a light sensor](https://rpi5.itgg.space/lessons/l33-grow-light-with-a-light-sensor/)
- [34. Watering with safety limits](https://rpi5.itgg.space/lessons/l34-watering-with-safety-limits/)
- [35. Build: automatic plant care](https://rpi5.itgg.space/lessons/l35-build-automatic-plant-care/)

</details>

<details>
<summary><b>Network and security box</b> · lessons 36–40</summary>

- [36. Pi-hole: block ads for the whole network](https://rpi5.itgg.space/lessons/l36-pi-hole-block-ads-for-the-whole-network/)
- [37. WireGuard VPN home](https://rpi5.itgg.space/lessons/l37-wireguard-vpn-home/)
- [38. Firewall and SSH hardening](https://rpi5.itgg.space/lessons/l38-firewall-and-ssh-hardening/)
- [39. Network monitor](https://rpi5.itgg.space/lessons/l39-network-monitor/)
- [40. Build: home network guardian](https://rpi5.itgg.space/lessons/l40-build-home-network-guardian/)

</details>

<details>
<summary><b>NAS and media server</b> · lessons 41–45</summary>

- [41. NVMe SSD on the M.2 HAT+](https://rpi5.itgg.space/lessons/l41-nvme-ssd-on-the-m-2-hat/)
- [42. Samba file shares](https://rpi5.itgg.space/lessons/l42-samba-file-shares/)
- [43. Automatic backups with rsync and cron](https://rpi5.itgg.space/lessons/l43-automatic-backups-with-rsync-and-cron/)
- [44. Media server load and cooling](https://rpi5.itgg.space/lessons/l44-media-server-load-and-cooling/)
- [45. Build: NAS health display](https://rpi5.itgg.space/lessons/l45-build-nas-health-display/)

</details>

<details>
<summary><b>Desk dashboard</b> · lessons 46–50</summary>

- [46. LCD clock and calendar](https://rpi5.itgg.space/lessons/l46-lcd-clock-and-calendar/)
- [47. System monitor](https://rpi5.itgg.space/lessons/l47-system-monitor/)
- [48. NeoPixel notification light](https://rpi5.itgg.space/lessons/l48-neopixel-notification-light/)
- [49. Focus timer with a rotary encoder](https://rpi5.itgg.space/lessons/l49-focus-timer-with-a-rotary-encoder/)
- [50. Build: desk dashboard](https://rpi5.itgg.space/lessons/l50-build-desk-dashboard/)

</details>

## ℹ️ About

Made by **Geevarghese K Thomas** as the Raspberry Pi 5 companion to the [ESP32 Workshop](https://esp32.itgg.space) and the [Flipper Zero Workshop](https://flipper.itgg.space).

- **Live site:** [rpi5.itgg.space](https://rpi5.itgg.space)
- **Board model:** Raspberry Pi 5 STEP model © Raspberry Pi Ltd, published under the MIT licence.
- **Source code:** not published. This repository holds screenshots and information only.

<sub>The screenshots and text in this repository are © Geevarghese K Thomas, all rights reserved. Raspberry Pi is a trademark of Raspberry Pi Ltd; this project is not affiliated with or endorsed by Raspberry Pi Ltd.</sub>
