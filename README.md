# <p align="center">Hi, I'm Him C. <img src="https://user-images.githubusercontent.com/72663882/171687151-bb31c996-c9d2-49c8-b593-734946893b23.gif" alt="waving hand gif" width="40" /></p>

<p align="center">
I'm a self-taught, project-driven programmer from Malaysia, daily driving Arch Linux.
</p>

<p align="center">
Most of my projects start as experiments and slowly turn into something more complete than I originally planned — from ESP32 devices and firmware mods to full-stack web apps.
</p>

<p align="center">
Full-stack web developer • Python & Node.js • Embedded systems (ESP32, Arduino) • 3D printing & CAD
</p>

<p align="center">
<a href="https://himc29.dev/"><img src="https://img.shields.io/badge/Portfolio-himc29.dev-22201E?style=for-the-badge" alt="Portfolio"></a>
</p>

---

## Featured Projects

### [HC-SoundBox](https://github.com/HimC29/hc-soundbox)

An ESP32 music player with OLED + rotary-encoder control, microSD playback via I2S DAC, Bluetooth A2DP streaming, onboard mini-games, and custom screensavers.

**What I worked on:**
- ESP32 firmware development from scratch (PlatformIO)
- OLED-based interface with rotary-encoder navigation and real-time volume control
- MP3/WAV playback from microSD via I2S DAC, plus Bluetooth A2DP audio streaming
- Onboard mini-games, screensavers, and RGB status feedback
- Making everything run smoothly on limited hardware

---

### [ApexTracker](https://github.com/HimC29/apextracker)

A Formula 1 companion app built with React Native and Expo (Android today, iOS in progress) — live results, standings, calendars, and history from the Jolpica F1 API.

**What I worked on:**
- Multi-screen mobile app with Expo Router and React Native — Home, Latest, Standings, Calendar, and History
- Live Formula 1 data integration using the Jolpica F1 API
- Shared client-side caching with React Context and custom hooks to avoid duplicate API requests
- Reusable UI components including leaderboards, segmented toggles, and pull-to-refresh views
- Sideloaded Android preview builds via GitHub Releases

---

### [WhoseBio](https://github.com/HimC29/WhoseBio)

A daily TikTok bio guessing game — one bio a day, five guesses, and every miss uncovers another hint.

**Live:** https://whosebio.himc29.dev/

**What I worked on:**
- Flask + SQLite backend with an atomic daily pick that cycles through creators without repeats
- Hint ladder, UTC puzzle reset, and a guess API that never leaks the answer
- Vanilla JS front end with localStorage progress and spoiler-free share results

---

## Connect With Me

<div>
<a href="https://himc29.dev/"><img src="https://img.shields.io/badge/Portfolio-himc29.dev-22201E?style=for-the-badge" alt="Portfolio"></a>
<a href="https://github.com/HimC29"><img src="https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white"></a>
<a href="mailto:hello@himc29.dev"><img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white"></a>
<a href="https://makerworld.com/en/@himc29"><img src="https://img.shields.io/badge/MakerWorld-ffffff?style=for-the-badge&logoColor=000000"></a>
</div>

---

## Technologies & Tools

[![My Skills](https://skillicons.dev/icons?i=html,css,js,react,expressjs,nodejs,mongodb,sqlite,python,c,arduino,linux,git,bash&perline=7)](#)

### Other things I’ve worked with
- ESP32 / Arduino projects (C / C++, PlatformIO)
- Bluetooth & Web Bluetooth communication, including encrypted BLE protocols
- Flask backend development
- Computer vision with OpenCV
- Linux (Arch) setup, scripting, and debugging
- Basic electronics and circuit wiring
- 3D printing
- CAD design in Onshape

---

## Hardware & Design

I like taking projects past the breadboard stage, so I also work on the physical side of things:

- **CAD:** Designing parts in [Onshape](https://www.onshape.com/)
- **3D Printing:** Printing and iterating on my own designs
- **MakerWorld:** Sharing models with the maker community on [my MakerWorld profile](https://makerworld.com/en/@himc29)

---

## Projects

### [url@himc29](https://github.com/HimC29/url-at-himc29)
A full-stack URL shortener (Flask + React + SQLite) with random 6-character links, destination preview, 30-day expiry, and rate-limiting + captcha abuse protection.

**Live demo:** https://url.himc29.dev/

---

### [Shell-Motorsports-Collection-Web-Controller](https://github.com/HimC29/Shell-Motorsports-Collection-Web-Controller)
A no-install Web Bluetooth controller for Shell RC cars that handles the car's encrypted BLE protocol, with a touch-friendly layout, turbo mode, and a live battery readout.

**Live demo:** https://shellrc.himc29.dev/

---

### [IronOS-BadApple](https://github.com/HimC29/IronOS-BadApple)
A Bad Apple!! music-video player modded into IronOS firmware for Pinecil-class soldering irons — custom OLED rendering, cross-compiled for RISC-V.

**Highlights:**
- Working inside a large embedded firmware project
- Custom OLED rendering
- Cross-compiling for RISC-V
- Low-level firmware modification

---

### [AsyncBitMatrix](https://github.com/HimC29/AsyncBitMatrix)
A lightweight, non-blocking C++ Arduino library for scanning keypad matrices — it returns a raw uint16_t bitmask (up to 16 keys, multi-key rollover included) and leaves debouncing and edge detection to the developer.

**Highlights:**
- Zero blocking — no delay() or long loops that freeze the microcontroller
- Multi-key rollover — multiple simultaneous key presses detected natively
- Unopinionated raw data — a uint16_t bitmask snapshot (up to 16 keys), with debouncing and edge detection handled by the developer
- Ultra-lightweight footprint

---

### [Arduino Acoustic Levitator](https://github.com/HimC29/arduino-acoustic-levitator)
An acoustic levitation system that suspends styrofoam beads in mid-air using a 40 kHz standing wave between opposing ultrasonic transducers — driven by an Arduino + DRV8833, with a custom 3D-printed alignment fixture.

**Highlights:**
- 40 kHz acoustic standing wave — opposing transducers trap tiny particles at the pressure nodes between them
- Direct hardware-timer firmware generates a precise phase-opposed square wave without loading the CPU clock
- Custom 3D-printed fixture keeps the transducers axially aligned — even a few millimetres of offset prevents levitation
- DRV8833 H-bridge + MT3608 boost converter drive the transducers at high amplitude, with schematics and STL files in the repo

---

### [camera-to-ascii-color](https://github.com/HimC29/camera-to-ascii-color)
Turns a webcam feed into live green ASCII art in the terminal, with grayscale conversion and frame skipping to keep it smooth.

---

<div align="center">

**More projects and details on my [portfolio](https://himc29.github.io/portfolio/).**

Made with ❤️ by [HimC29](https://github.com/HimC29)

</div>
