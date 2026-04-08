# ddplayer DAC — Raspberry Pi Sound Driver with External Clock Support

## Motivation

Most Raspberry Pi audio HATs rely on the BCM2835's internal PLL to generate the master clock
(MCLK) for the DAC. The Pi's PLL is a general-purpose fractional divider — it can approximate
any frequency, but the result carries measurable jitter. For casual audio this is fine, but for
high-fidelity playback the clock noise directly modulates the analog output, degrading
signal-to-noise ratio and stereo separation.

The problem is worse than it sounds: audio sample rates fall into two mathematically
incompatible families that require different base oscillator frequencies:

| Family   | Base oscillator   | Sample rates derived from it       |
|----------|-------------------|------------------------------------|
| 44.1 kHz | 22.5792 MHz       | 11025, 22050, 44100, 88200, 176400 |
| 48 kHz   | 24.576 MHz        | 48000, 96000, 192000               |

No single oscillator can produce exact integer ratios for both families. A PLL can
fake it, but at the cost of jitter. The audiophile solution is to use two dedicated
low-jitter crystal oscillators — one per family — and switch between them based on the
requested sample rate.

**The ddplayer DAC driver exists to solve exactly this problem.** It manages an external clock
generator board that carries independent oscillators for both clock domains, selecting the
correct one at runtime via GPIO lines whenever the sample rate changes. The result is a
bit-perfect, jitter-free master clock for every supported sample rate from 11.025 kHz to
192 kHz.

## Supported Hardware

### DAC Chip

**Texas Instruments PCM5102A** — a 32-bit, 384 kHz capable stereo DAC with an integrated
line-level output driver. The PCM5102A is a "hardware-configured" DAC with no I2C/SPI
control interface; all configuration is done via pin strapping. This makes it ideal for
simple, high-quality designs where software codec complexity is unwanted.

Key PCM5102A characteristics relevant to this driver:
- Accepts I2S input up to 32 bits, up to 384 kHz
- Requires an external system clock (SCK/MCLK) or can derive timing from BCLK
- The ddplayer board feeds it a clean external MCLK from the clock generator

### Clock Generator

An external clock generator board controlled via three GPIO lines. The board carries
oscillators for both the 22.5792 MHz (44.1k family) and 24.576 MHz (48k family) clock
domains. The three GPIOs encode which oscillator output and divider/multiplier setting
to activate:

| Sample Rate | clock4844 | clock48192 | clock96192 | Clock Domain | MCLK Rate  |
|-------------|-----------|------------|------------|--------------|------------|
| 11025 Hz    | 0         | 0          | 0          | 44.1 kHz     | 22.5792 MHz |
| 22050 Hz    | 0         | 0          | 0          | 44.1 kHz     | 22.5792 MHz |
| 44100 Hz    | 0         | 1          | 0          | 44.1 kHz     | 22.5792 MHz |
| 48000 Hz    | 1         | 1          | 0          | 48 kHz       | 24.576 MHz  |
| 88200 Hz    | 0         | 0          | 1          | 44.1 kHz     | 22.5792 MHz |
| 96000 Hz    | 1         | 0          | 1          | 48 kHz       | 24.576 MHz  |
| 176400 Hz   | 0         | 1          | 1          | 44.1 kHz     | 22.5792 MHz |
| 192000 Hz   | 1         | 1          | 1          | 48 kHz       | 24.576 MHz  |

The `clock4844` line selects the clock family (0 = 44.1 kHz, 1 = 48 kHz). The
`clock48192` and `clock96192` lines configure the multiplier stage for the target sample
rate within that family.

### GPIO Connections

The driver uses five GPIO lines on the Raspberry Pi header:

| GPIO | Function    | Direction | Description                              |
|------|-------------|-----------|------------------------------------------|
| 5    | clock4844   | Output    | 44.1k / 48k clock family select          |
| 6    | clock48192  | Output    | Clock multiplier control bit 0            |
| 13   | clock96192  | Output    | Clock multiplier control bit 1            |
| 16   | mute        | Output    | Hardware mute (active high during switch) |
| 26   | reset       | Output    | DAC hardware reset (active high)          |

GPIO pin numbers are configured in the device tree overlay (`ddplayer-dac.dts`) and can
be changed to match your hardware wiring.

### Raspberry Pi Compatibility

- Raspberry Pi 2 (32-bit)
- Raspberry Pi 3 (32-bit and 64-bit)
- Raspberry Pi 4 (32-bit and 64-bit)
- Raspberry Pi 5 (64-bit)

The driver uses the BCM2835 I2S peripheral, which is present on all Pi models. On the
Pi 5 (BCM2712), the I2S controller is register-compatible and uses the same `bcm2835-i2s`
kernel driver.

## Driver Functionality

### What the driver does

This is an **ASoC machine driver** — the glue layer that ties together the BCM2835 I2S
platform driver (CPU DAI) and the PCM5102A codec driver (codec DAI) into a working sound
card. On top of this standard plumbing, it adds:

1. **Automatic clock domain switching** — When ALSA negotiates hardware parameters
   (`hw_params`), the driver reads the requested sample rate, activates the correct
   oscillator on the external clock board via GPIO, and configures the I2S bit clock ratio
   (fixed at 64 = 32 bits per channel, stereo).

2. **Glitch-free clock transitions** — The driver asserts the hardware mute line before
   switching clocks and de-asserts it after the new clock is stable. This prevents audible
   pops or clicks during sample rate changes.

3. **Hardware reset on init** — The DAC reset line is asserted during driver initialization
   to ensure the PCM5102A starts from a known state.

4. **External clock as bit clock provider** — The DAI link is configured with
   `SND_SOC_DAIFMT_CBP_CFP` (codec provides bit clock and frame clock). The external clock
   generator drives the timing, not the Pi's internal PLL. This is the key architectural
   difference from most Pi audio HATs.

### What the driver does NOT do

- No volume control, EQ, or DSP — the PCM5102A has no software-accessible registers.
  Use ALSA's `softvol` plugin or an upstream mixer if you need software volume.
- No recording — this is a playback-only (DAC) driver.
- No I2C/SPI communication — the PCM5102A is hardware-configured only.

## Architecture

```
 +-----------+      I2S (BCLK, LRCLK, DATA)      +------------+
 |           |-------------------------------------| PCM5102A   |---> Line Out
 | BCM2835   |                                     | DAC        |
 | I2S       |      MCLK                           +------------+
 | Peripheral|                                          ^
 +-----------+                                          |
      ^                                                 |
      |               +-------------------+             |
      |               | External Clock    |-------------+
      |               | Generator Board   |
      |               |                   |
      |               | 22.5792 MHz XTAL  |
      |               | 24.576 MHz XTAL   |
      |               +-------------------+
      |                    ^  ^  ^
      |                    |  |  |
 +----+--------------------+--+--+---+
 | Raspberry Pi GPIO                 |
 |                                   |
 |  GPIO 5  -> clock4844 (family)    |
 |  GPIO 6  -> clock48192 (mult 0)  |
 |  GPIO 13 -> clock96192 (mult 1)  |
 |  GPIO 16 -> mute                 |
 |  GPIO 26 -> reset                |
 +-----------------------------------+
```

### ASoC Layer Diagram

```
 +--------------------------------------------+
 | ALSA User Space (aplay, mpd, etc.)         |
 +--------------------------------------------+
                     |
 +--------------------------------------------+
 | ASoC Machine Driver (this driver)          |
 | - Clock switching logic                    |
 | - Mute/reset GPIO management              |
 | - DAI link configuration                  |
 +--------------------------------------------+
          |                        |
 +------------------+    +-------------------+
 | CPU DAI          |    | Codec DAI         |
 | bcm2835-i2s      |    | pcm5102a-codec    |
 | (I2S platform)   |    | (dummy codec)     |
 +------------------+    +-------------------+
```

## Building and Installing

See `AGENT_INSTRUCTIONS.md` for detailed step-by-step build and install instructions.

Quick start on a Raspberry Pi with kernel headers installed:

```bash
sudo apt install build-essential device-tree-compiler raspberrypi-kernel-headers
make
sudo make install
echo 'dtoverlay=ddplayer-dac' | sudo tee -a /boot/firmware/config.txt
sudo reboot
```

## Verifying Operation

After reboot:

```bash
# Check the card is registered
aplay -l
# Expected: card N: sndrpiddplayerd [snd_rpi_ddplayer_dac], device 0: ddplayer DAC ...

# Check driver loaded and probed successfully
dmesg | grep -i ddplayer

# Play a test tone
speaker-test -c 2 -D plughw:CARD=sndrpiddplayerd

# Play a FLAC file at native sample rate (no resampling)
aplay -D plughw:CARD=sndrpiddplayerd /path/to/music.wav
```

## Version History

| Kernel    | Status  | Notes                                          |
|-----------|---------|-------------------------------------------------|
| 4.14      | Legacy  | Original driver, old ASoC codec/dai_link API    |
| 6.x       | Current | Ported to component API, DAILINK macros, devm   |

## License

GPL v2 — see `SPDX-License-Identifier` in source files.

## Author

Dima Sivov <dsivov@gmail.com>

Based on the HiFiBerry DAC driver by Florian Meier.
