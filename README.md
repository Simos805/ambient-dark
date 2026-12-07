# Ambient Dark

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="AmbientDark-Dark.png">
  <img src="AmbientDark-Light.png" alt="Ambient Dark icon" width="128">
</picture>

Automatically switch macOS between Light and Dark Mode based on the light in your room, not the time of day. Ambient Dark is a standalone menu bar app. It changes appearance, not display brightness.

**Requires an Apple Silicon Mac and macOS 26.3 or later.**

[Download Ambient Dark](../../releases/latest)

## Screenshot

<img src="ambient-dark-screenshot.png" alt="Ambient Dark settings in English" width="420">

## Features

- **Sensor mode:** Uses the ambient light sensor of your main display. Set your own light threshold and switching delay. Separate thresholds for entering and leaving Dark Mode prevent repeated switching near the cutoff.
- **Fresh check on wake:** Rechecks room light when the display wakes or when you resume Sensor mode, without waiting for the normal delay.
- **System mode:** Leave appearance in macOS’s hands. The first launch leaves your existing appearance setting alone.
- **Menu bar controls:** Pause sensor checks, launch quietly at login, or hide the menu bar icon.
- **12 languages**, including Portuguese for Portugal and Brazil.

## Installation

Download `Ambient.Dark.1.1.dmg` from Releases, drag **Ambient Dark** to Applications, then open it and choose **Sensor**. The app is ad-hoc signed, not notarized by Apple. If macOS blocks first launch, see [Apple’s guidance](https://support.apple.com/en-us/102445).

With the default settings, Sensor mode switches to Dark below 100 lux or back to Light above 125 lux after 30 seconds. You can adjust the threshold and delay in the app.

## Display compatibility

Supports the built-in ambient light sensor on Apple Silicon MacBooks. External sensors must expose readable illuminance over standard USB HID. Ambient Dark’s automatic Light/Dark switching has been tested on Apple Studio Display XDR. The standard Apple Studio Display has not been verified. If more than one sensor is available, you can pair one with the main display in settings. If no compatible sensor is available, your appearance stays unchanged.

While your Mac is locked, macOS may not show the change until you unlock. It won’t change appearance on the FileVault sign-in screen. Settings stay on your Mac; there’s no account or analytics.

## Feedback

For a bug or compatibility report, open an issue with your macOS version, display model, and Ambient Dark version. This repository distributes the app and documentation, not the source code.
