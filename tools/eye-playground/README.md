# OliEyes Playground

A standalone browser companion for [OliEyes](https://github.com/Oliray-ka/OliEyes). Design expressive monochrome robot eyes and preview them on a simulated 128×64 OLED.

## Run

Open `index.html` in any modern browser. No build step, package manager, server, or external dependencies are required.

## Features

- Live 128×64 OLED preview with optional pixel grid and scanlines.
- Eight expressions: neutral, happy, sleepy, surprised, angry, curious, sad, and focused.
- Controls for eye width, height, roundness, spacing, pupil size, gaze, and animation speed.
- Automatic and manual blinking; green, cool-white, and amber preview tints.
- Export settings as JSON, copy a C++ configuration snippet, or save the preview as PNG.

## Notes

The exported C++ values are a starting point, not a drop-in patch for every OliEyes sketch. Map the constants to the names and units used by your firmware. The tint affects only the browser preview; SSD1306/SH1106 panels remain monochrome. The page runs locally, makes no network requests, and does not connect to or flash an ESP32.
