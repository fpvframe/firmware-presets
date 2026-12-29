# FPVFRAME Betaflight presets

**Beta, not flight-tested yet.** All presets were tested in the Betaflight simulator (2026.12.2), but they have not been flown yet.

## Add the source in Betaflight Configurator

1. Open the **Presets** tab.
2. Click **Preset sources...**, then **Add new source**.
3. Enter a name (for example `FPVFRAME`), URL `https://github.com/fpvframe/firmware-presets` and GitHub branch `master`.
4. Click **Save**, then **Make Active**, then **OK**.

These presets are for Betaflight firmware **2026.12**. If the Configurator warns about a different firmware version, click **Cancel**.

## Before you load a preset

- Click **Save backup** on the Presets tab and keep the file. You can restore it with **Load backup** or in the CLI.
- Remove the propellers before you check modes and motors.

## Load and check

1. Open the preset, click **Pick**, read the **WARNING!** dialog and click **Agree**.
2. Click **Save and Reboot** to apply the picked preset.
3. Set up your modes, ports, receiver and failsafe yourself; the presets do not set them.
4. For GPS, check GPS and compass and calibrate the compass at the flying site. Check board and compass orientation and motor order without propellers.
5. Fly carefully on your first flight.
6. Send feedback to info@fpvframe.ch.

## Models - Beta, not flight-tested yet

**Basic** is our tune with PIDs, filters, rates and OSD. **GPS** adds GPS and compass. All model presets use the same Actual Rates. OmniX, skky35 and Cityflitzer are only for our ready-built drone with original motors (12 magnets). skky35 and OmniX come as one file each: skky35 is the GPS tune and OmniX is the Basic tune.

| Model | Basic | GPS |
|---|---|---|
| RangeX Mini | Yes | Yes |
| OmniX | Yes (one file) | No |
| FlowX V2 | Yes | Yes |
| FlowX Mini V2 Lite | Yes | Yes |
| FlowX Mini V2 6S | Yes | Yes |
| StickiX 2.5 inch | Yes | No |
| StickiX 3 inch | Yes | No |
| StickiX 3 inch 1S | Yes | No |
| NakeX 2 | Yes | No |
| NakeX 2.5 V1 | Yes | No |
| NakeX 2.5 V2 | Yes | No |
| Cityflitzer | Yes | Yes |
| skky35 | No | Yes (one file) |
| CinematiX 35 | Yes | No |
| CinematiX 360 | Yes | No |
| CinematiX 4 | Yes | No |
| CinematiX 5 | Yes | Yes |
| CinematiX 5X8 | Yes | Yes |
| CinematiX 6X8 | Yes | Yes |
| KinomatiX | Yes | Yes |
| KinomatiX Lite | Yes | Yes |
| KinomatiX 11 | Yes | Yes |
| RangeX Pro | Yes | Yes |
| RangeX Epic V2 | Yes | Yes |
| PractiX V2 5 inch | Yes | No |
| Pavo Femto | Yes | No |

## Separate presets - Beta, not flight-tested yet

These presets are not part of the model files. Pick them separately on top of a model preset.

- **FPVFRAME OSD – Standard (Beta):** Our standard OSD layout for DJI O3/O4 HD digital video without GPS fields.
- **FPVFRAME OSD – Long Range (Beta):** Our Long Range OSD layout with GPS fields for DJI O3/O4 HD digital video.
- **AUX Modes Laurin – ELRS (Beta):** Laurin's AUX mode switches for ExpressLRS; it replaces all existing modes and puts ARM on AUX 1 (ANGLE stays on AUX 5).
- **AUX Modes Laurin – Crossfire (Beta):** Laurin's AUX mode switches for Crossfire; it replaces all existing modes and puts ARM on AUX 1.

The two OSD presets change only the OSD settings. The two AUX mode presets change only the modes: they set all 20 AUX slots and clear the unused ones. Remove the propellers before you check the Modes tab.
