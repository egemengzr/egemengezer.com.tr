## Goal

Make Pulsesystech's AR0234 global-shutter camera module usable on the Raspberry Pi Compute Module 4 through the standard V4L2 interface. The company had an NVIDIA Jetson driver for the module but nothing for the Raspberry Pi.

## Architecture

```pipeline The driver configures the sensor over I2C; frames flow over CSI-2 into Unicam
AR0234 sensor | 1920×1200, global shutter, 10-bit raw
MIPI CSI-2 | 2 lanes
Unicam | the Raspberry Pi's CSI receiver
V4L2 | frames on /dev/video, controls on /dev/v4l-subdev
Application | v4l2-ctl, GStreamer, Python
```

## What I did

- Adapted an open-source AR0234 V4L2 driver (GPL-2.0) to the company's module, and checked its register values (PLL, lane rate, line time, gain range, trigger registers) one by one against the company's Jetson driver.
- **27 MHz oscillator:** The source driver assumed 24 MHz. Our module has a 27 MHz oscillator, so the sensor was overclocked by 12.5%, the lane rate rose to ~1012 Mbps, and frame rate and exposure timing were off. I added a PLL table with `PRE_PLL_CLK_DIV = 9` and `PLL_MULTIPLIER = 150`, giving 27 / 9 × 150 = 450 MHz VCO. The driver picks the table from the clock in the device tree.
- Raised the power-up delay from 6.2 ms to 10 ms, close to what the Jetson side uses for this module.
- **External trigger:** Enabled by a module parameter or an overlay option; the trigger arrives as a pulse from a GPIO.
- **Installation:** The driver ships as a DKMS package together with its device tree overlay, so the module rebuilds itself after a kernel update. Fixed two installer bugs: a stale-install lookup that stopped a second install, and source files left root-only under `/usr/src`.
- Python test scripts that use V4L2 directly, without libcamera: single frame, external trigger and H.264 live stream.

## Validation

CM4 + Waveshare CM4-IO-BASE-A, Raspberry Pi OS (Trixie), kernel 6.18.

| Test | Result |
| --- | --- |
| Raw stream, 1920×1200 | 100+ FPS, at the limit of the 2-lane link |
| Global shutter | Tested with a spinning fan; no rolling-shutter skew on the blades |
| External trigger | 7/7 triggers produced a frame after waits of up to 2 minutes |
| H.264 live stream | 960×600, watched live over UDP on another computer |
| Build | Clean with `-Werror`, installed through DKMS |
