# Eyelash Peripherals Corne - ZMK Firmware

**This keyboard is not the same as [foostan's Corne](https://github.com/foostan/crkbd). It will not work with standard `corne` firmware.**

![Photo of Eyelash Peripherals Corne](https://ae01.alicdn.com/kf/Sa797fee25edd44248fbfdb0e13d44e00B.jpg)

This repository provides ZMK firmware for the Eyelash Peripherals Corne keyboard with **both OLED displays and ZMK Studio support** working simultaneously.


## Features

✅ **OLED Displays** - Custom status screens with nice!oled widgets on both halves
✅ **ZMK Studio** - Real-time keymap editing via USB (left half only)
✅ **Rotary Encoder** - Volume control and scrolling support
✅ **RGB Underglow** - WS2812 LED support, with a different color per layer
✅ **Soft Power-Off** - Q+S+Z combo for deep sleep
✅ **Mouse Keys** - Pointing device support

## Differences from Upstream

This fork differs from the standard Eyelash Corne configuration:

### Architecture Changes

- **Modular approach**: Uses `eyelash_nano` board + `eyelash_corne` shield + `nice_oled` shield
- **Local shield definitions**: Includes `boards/shields/eyelash_corne/` for keyboard matrix and OLED hardware
- **Studio integration**: Left half configured with `studio-rpc-usb-uart` snippet and Studio flags

### Module Dependencies

```yaml
# config/west.yml
- zmk-board-eyelash    # Provides eyelash_nano board
- zmk-nice-oled        # Provides OLED widgets (mctechnology17)
```

### Build Configuration

The left half builds with ZMK Studio enabled while maintaining OLED functionality:

```yaml
- board: eyelash_nano
  shield: eyelash_corne_left nice_oled
  snippet: studio-rpc-usb-uart
  cmake-args: -DCONFIG_ZMK_STUDIO=y -DCONFIG_ZMK_STUDIO_LOCKING=n
```

## Getting Started

### Fork and Setup

1. **Fork this repository**
   Click the "Fork" button at the top-right of this page

2. **Enable GitHub Actions**
   Go to the **Actions** tab in your fork and enable workflows

3. **Make changes** (optional)
   - Edit `config/eyelash_corne.keymap` to customize your layout
   - Edit `config/eyelash_corne.conf` to customize OLED widgets (see below)

4. **Build firmware**
   - Push changes to trigger automatic builds
   - Or manually trigger via Actions → "Build ZMK firmware" → "Run workflow"

5. **Download firmware**
   - Go to Actions → Latest workflow run → Artifacts
   - Download the `.uf2` files

### Flashing Firmware

1. **Enter bootloader mode**:
   - Double-tap the reset button on each half, OR
   - Press the `&bootloader` key (config layer, Layer 3, left side)

2. **Flash the firmware**:
   - Keyboard appears as a USB drive
   - Drag the appropriate `.uf2` file to the drive
   - For ZMK Studio: Use `eyelash_corne_studio_left.uf2` for the left half
   - Right half automatically reboots after flashing

3. **Repeat for other half** if needed

## ZMK Studio

### USB Serial Devices

When you connect the **left half** via USB, you'll see **two serial devices**:

- **ttyACM0** - Console/logging device (for debugging)
- **ttyACM1** - Studio RPC device (for ZMK Studio) ← **Use this one**

This is **expected behavior**. ZMK Studio should automatically connect to ttyACM1.

### Using Studio

1. **Connect left half via USB**
2. **Visit [zmk.studio](https://zmk.studio/)** in Chrome/Edge
3. **Click "Connect"** - it should detect ttyACM1
4. **Unlock the keymap**: Press `&studio_unlock` key (config layer, Layer 3, top-left)
5. **Edit your keymap** in real-time!

**Note**: The right half does NOT have Studio support to save resources.

### Studio Limitations

- **Encoders not editable**: Encoder bindings must be set in `config/eyelash_corne.keymap` - they cannot be edited via Studio
- **USB connection only**: Left half must be connected via USB (Studio over BLE not configured)

## OLED Widget Customization

The OLED displays use the [zmk-nice-oled](https://github.com/mctechnology17/zmk-nice-oled) module, which is **highly customizable** through Kconfig options in `config/eyelash_corne.conf`.

### Available Options

Uncomment and modify these options to customize your displays:

```conf
# Central screen (left half) options:
CONFIG_NICE_OLED_WPM_DISPLAY=0     # 0=number, 1=speedometer, 2=graph, 3=Luna, 4=Bongo Cat
CONFIG_NICE_OLED_LOGO_DISPLAY=y    # Show ZMK logo
CONFIG_NICE_OLED_MOD_DISPLAY=y     # Show modifier indicators (Ctrl, Shift, Alt, Gui)
CONFIG_NICE_OLED_HID_DISPLAY=y     # Show HID indicators (CapsLock, etc)

# Peripheral screen (right half) options:
CONFIG_NICE_OLED_ART_DISPLAY=0     # 0=Gem, 1=Cat, 2=Head, 3=Pokemon, 4=Spaceman
CONFIG_NICE_OLED_SMART_BAT=y       # Smart battery animation
CONFIG_NICE_OLED_SLEEP_ART=y       # Show art when display sleeps
```

### WPM Display Modes

- **0** - Numeric WPM counter
- **1** - Speedometer visualization
- **2** - Graph visualization
- **3** - Luna (animated character that runs faster with typing)
- **4** - Bongo Cat (animated cat that plays faster with typing)

### Art Display Modes

- **0** - Gem animation
- **1** - Cat animation
- **2** - Head animation
- **3** - Pokemon animation
- **4** - Spaceman animation

For the complete list of customization options, see the [zmk-nice-oled documentation](https://github.com/mctechnology17/zmk-nice-oled).

## Special Features

### Soft Power-Off

Press **Q + S + Z** simultaneously and hold for 2 seconds to enter deep sleep. The keyboard cannot be awakened by key presses - press the reset button once to wake it.

### Per-layer RGB underglow

Stock ZMK (v0.3.0) has a single global underglow color, so this repo adds a
small module (`src/layer_rgb.c`, wired up by `CMakeLists.txt`, `Kconfig`,
`dts/bindings/` and `zephyr/module.yml`) that changes the underglow whenever
the active layer changes. The colors live in
[`config/layer_rgb.dtsi`](config/layer_rgb.dtsi):

```dts
main   { layer = <0>; color-hsb = <160 100 60>; effect = <3>; };
number { layer = <1>; color-hsb = <30 100 60>;  effect = <0>; };
```

- The **highest active layer that has an entry** sets the color. A layer with
  no entry falls through to the next lower one.
- `effect`: 0 solid, 1 breathe, 2 spectrum, 3 swirl (optional). `speed`: 1-5 (optional).
- The dongle tracks layers and sends each change to both halves through the
  regular `&rgb_ug` behavior, so **only the dongle needs reflashing** after
  you change colors. (The module is off on the halves, which are built as
  peripherals.)
- `&rgb_ug RGB_ON` / `RGB_OFF` still turn the lights on and off. Hue and
  brightness keys still work, but the next layer change overrides them.
- ZMK saves the underglow state to flash about 60 s after the last change, as
  it does for the `&rgb_ug` keys. A half that wasn't connected when the
  dongle sent a color shows its saved color until the next layer change.

#### Emulator

Open [`rgb-emulator/index.html`](rgb-emulator/index.html) in a browser (just
double-click it, no server needed). It draws this keymap's layout and legends
and simulates the firmware's effects. Hold or toggle layers to preview them
(holding *number* and *utility* together shows *config*, like the keymap's
conditional layer), adjust each layer's color, effect and speed, then copy or
download the generated `layer_rgb.dtsi` into `config/`. The key legends are
baked into the page, so if you change `eyelash_corne.keymap` they won't
update. The colors and export still work.

### Display Simulator

[`oled-emulator/`](oled-emulator/) is a browser simulator for all three
displays, styled after
[keymap-editor](https://github.com/nickcoutsos/keymap-editor). The panels
aren't an imitation: they run **real LVGL 8.3.7** (the revision ZMK v0.3.0's
Zephyr pins) and the firmware's own display code, **zmk-nice-oled** on the
halves and **zmk-dongle-display** on the dongle, compiled to WebAssembly. A
port of Zephyr's display glue and ZMK's event, activity and WPM code drives
them.

Every panel is a **160×68 Sharp memory LCD** (LS011B7DH03, the nice!view's
panel). The halves show it portrait, the dongle landscape. Note that
`build.yaml` and the shield devicetree still describe OLEDs: `nice_oled` on a
128×32 SSD1306, and a 128×64 SH1106 on the dongle. So the simulator builds the
halves with zmk-nice-oled's own 160×68 shield, `nice_epaper`, and mounts the
same panel on the dongle (`oled-emulator/lvgl-sim/panels/`). The rest comes from
this repo's files.

- **Typing**: three keys pressed in turn at 30 WPM (adjustable), on the left
  half, the right half, or split across both. Each press counts as activity on
  that half and reaches the dongle as the split central, which computes WPM
  and shows modifiers. ZMK's blank-on-idle and deep sleep run on their real
  timers. A memory LCD can't blank, so on idle its last image stays while
  updates stop.
- **Displays**: battery levels, USB power, each half's split link, the
  dongle's output (USB or BLE profile), modifiers and Caps Lock, all live.
  "Central" boots the left half as split central, to preview nice!oled's
  central screen.
- **Art**: drop a GIF, images or a video. Dither it (six methods side by side)
  and play it in nice!oled's animation slot or on a bare screen, on either
  half, both, or the dongle.
- **Config**: edit `CONFIG_NICE_OLED_*` positions, timing and the animation;
  they apply in milliseconds.
- **IDE**: edit any source, `.conf`, Kconfig, `CMakeLists.txt` or devicetree
  file and press Build. The page re-evaluates the configuration (Python in the
  browser), recompiles only what changed with clang compiled to WebAssembly,
  links, and swaps the new firmware into that display. Errors link to the
  line; a failed build leaves the display on its last good build. Edits stay
  in your browser until you reset them.
- **Export**: your frames as nice!oled-format `lv_img_dsc_t` arrays, the
  `.conf` lines you changed, and PNG snapshots.

Open `oled-emulator/index.html` straight from a checkout for everything but the
IDE. The IDE needs the GitHub Pages site, which
[`.github/workflows/pages.yml`](.github/workflows/pages.yml) builds and
publishes on pushes to `main`. Turn it on once under **Settings → Pages →
Source: GitHub Actions**.

The compiled displays live in `oled-emulator/lvgl-sim.js`; rebuild it after
changing display settings in a `.conf` file or `build.yaml`. You need git,
clang and wasm-ld (stock LLVM, no Emscripten):

```sh
pip install kconfiglib
python3 oled-emulator/lvgl-sim/build.py              # pinned zmk-nice-oled
python3 oled-emulator/lvgl-sim/build.py --nice-oled-rev main
```

`--wasm2js PATH` also writes `lvgl-sim-js.js`, the same modules as plain
JavaScript for viewers that block WebAssembly. `--ide --vendor NODE_MODULES`
writes the IDE's prebuilt objects and copies its browser toolchain
(`@yowasp/clang`, `pyodide`, `codemirror`) into the site, as the Pages workflow
does. The build evaluates the real Kconfig files against this repo's `.conf`
files and `build.yaml`, then compiles the sources each module's CMakeLists
picks.

### Encoder Functions

- **Main**: horizontal scroll. **Click the encoder** to toggle the konbini layer (Layer 4), where the encoder scrolls vertically; click again to go back.
- **Number (Layer 1)**: volume up/down
- **Utility (Layer 2)**: RGB brightness
- **Config (Layer 3) / konbini (Layer 4)**: vertical scroll
- **Mouse (Layer 5)**: falls through to main (horizontal scroll). Turn it on from utility by tapping the middle left thumb; tap it again to turn it off.

## Troubleshooting

### OLEDs not working

- Ensure you flashed firmware built with the `nice_oled` shield
- Check that `CONFIG_ZMK_DISPLAY=y` is set (it should be by default)
- Verify the nice_oled module is present in `config/west.yml`

### Studio not connecting

- Make sure you're connecting the **left half** via USB
- Try the second serial device (ttyACM1) if the first doesn't work
- Press the `&studio_unlock` key to enable editing
- Check that you flashed `eyelash_corne_studio_left.uf2` on the left half

### Encoder not responding

- Verify encoder is physically installed correctly
- Check that `CONFIG_EC11=y` is enabled
- Ensure encoder bindings are set in your keymap's `sensor-bindings`

## Local Development

For local builds instead of GitHub Actions:

```bash
# Initialize west workspace
west init -l config/
west update

# Build left half with Studio support
west build -b eyelash_nano -d build/left -- \
  -DSHIELD="eyelash_corne_left nice_oled" \
  -DSNIPPET=studio-rpc-usb-uart \
  -DCONFIG_ZMK_STUDIO=y \
  -DCONFIG_ZMK_STUDIO_LOCKING=n

# Build right half
west build -b eyelash_nano -d build/right -- \
  -DSHIELD="eyelash_corne_right nice_oled"
```

## Vial Layout (W-Corne)

[`vial/eyelash_corne_wcorne.vil`](vial/eyelash_corne_wcorne.vil) is this keymap as a Vial layout for the W-Corne (46 keys). It maps the encoder and the d-pad to the board's two extra switches per half. Load it in [vial.rocks](https://vial.rocks) with **File → Load saved layout**. See [`vial/README.md`](vial/README.md) for the substitutions. It doesn't update automatically: after editing the ZMK keymap, change the matching keys in Vial too.

## Resources

- **ZMK Firmware**: <https://zmk.dev/>
- **ZMK Studio**: <https://zmk.studio/>
- **nice!oled Module**: <https://github.com/mctechnology17/zmk-nice-oled>
- **Eyelash Board**: <https://github.com/a741725193/zmk-board-eyelash>
- **Original Corne**: <https://github.com/foostan/crkbd>

## Keymap Diagram

![Diagram of config/eyelash_corne.keymap](keymap-drawer/eyelash_corne.svg "generated by @caksoylar's Keymap Drawer")

## Credits

- **ZMK Firmware** - [zmkfirmware](https://github.com/zmkfirmware)
- **nice!oled widgets** - [mctechnology17](https://github.com/mctechnology17/zmk-nice-oled)
- **Eyelash Peripherals hardware** - [a741725193](https://github.com/a741725193)
- **Corne keyboard design** - [foostan](https://github.com/foostan/crkbd)
