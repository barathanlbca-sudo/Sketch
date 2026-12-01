# Sketch Guide

Open-source (MIT) Android app. Pick a photo and get six on-device steps for sketching it on paper:
proportion grid, big shapes, outlines, dark shadows, mid-tones, finishing. No network, no accounts.

## Features
- Pick or take a photo (EXIF rotation handled)
- Crop to the part you want to draw: movable, resizable box with ratio presets (Free, 1:1, 3:4, 4:3, 2:3, 3:2, 9:16, 16:9)
- Adjustable proportion grid (2 to 8 columns)
- Export all steps as a printable A4 PDF
- Coaching tip per step, generated offline from your photo's shape, brightness, contrast and detail. No API key, no network, no account

## Privacy and safety
No internet permission, encrypted autosave, optional screen-lock protection, no backups. Details in SECURITY.md.

## Build without Android Studio
Push this folder to a GitHub repo. The included workflow builds the APK; download it from the Actions tab under Artifacts (SketchGuide-debug-apk).

## Build
1. Install Android Studio (Koala or newer).
2. File > Open > this folder. Let Gradle sync (it creates the wrapper).
3. Run on a device or emulator (Android 7.0+).

## Ideas for contributors
- Export steps as a printable PDF
- Adjustable grid size and number of tone levels
- Camera capture, portrait/landscape modes
- Optional on-device ML for smarter shape detection
