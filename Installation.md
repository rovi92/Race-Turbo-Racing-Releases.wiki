# Installation and first launch

[Italiano](Installazione-e-primo-avvio) · [Wiki home](Home)

## Requirements

- 64-bit Windows and a camera recognized by Windows.
- A **Full HD 1080p (1920 × 1080)** camera and at least **30 FPS actually processed** by the app during testing.
- A rigid camera mount positioned approximately **30 cm above the track**, with a clear view of the finish line and detection area.
- **2 to 8 participants**, each with a registered car.

LapLens is designed for **1:76 and 1:64 scale** cars. Other scales may be tried, but are outside the reference setup and are not guaranteed to work.

The .NET runtime is included in the installer. Minimum CPU, RAM and GPU specifications have not yet been established through sufficient testing. The camera's advertised resolution and FPS do not guarantee that the computer processes the same number of frames: check the image and processed FPS in the detections view, including while cars pass. A camera delivering 30 FPS does not meet the requirement if the app processes fewer than 30 FPS.

The 30 cm height is a reference for framing and drawing the ROI, not a universal guarantee. Lens, lighting, track dimensions and car speed may require adjustments and testing.

## Install

1. Open the [0.0.206 beta release](https://github.com/rovi92/Race-Turbo-Racing-Releases/releases/tag/v0.0.206) and download **LapLens-Setup-0.0.206-win-x64.exe**.
2. Close any running copy of the app and run the installer.
3. Choose the installation folder and optionally create a desktop shortcut.
4. Launch LapLens and connect the camera.

The installer is not Authenticode-signed, so Windows may identify the publisher as unknown. Download it from the official release page.

The Home screen offers a new race, race history, settings and patch notes. Select an interface language with the flags.

Continue with [camera and track setup](Camera-and-track).
