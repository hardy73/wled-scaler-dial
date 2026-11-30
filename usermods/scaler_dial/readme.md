# Scaler Dial (Nextion ONX2424G013)

WLED usermod for the round Nextion ONX2424G013 dial when it is used as the control panel of the
"LED Strip Scaler" main controller.

- WLED renders its effects on the dial and sends the pixels to the main controller with a normal
  WLED LED output of type **DDP RGB (network)**.
- The dial is plugged into the main controller with its USB-C cable. The main controller is USB host,
  powers the dial and exchanges control messages with this usermod (one JSON object per line).
- Alternatively the dial links over WLAN (needs its own 5 V supply): the main controller announces itself
  every 2 s by UDP broadcast on port 4050, the dial connects by TCP to port 4050 and logs in with the pairing
  code shown in the main controller's web UI (System → Dial per WLAN). When USB is connected, USB is used.
- Display and knob show the active program slot of the main controller and control its master brightness.

## Touch panels

The same usermod folder also builds the touch panel firmware for the OpenNextion ONX3248G035 (3.5", env
`scaler_panel_35`) and ONX2432G028 (2.8", env `scaler_panel_28`), selected with `-D SCALER_PANEL=35/28`
(`scaler_panel.cpp`, display and touch in `panel_display.h`). WLED runs on the panel like on the dial; the link to
the main controller is WLAN only (the USB-C port is a CH340K UART bridge). The shared link code is in `scaler_link.h`.

Pins (from the OpenNextion ESP-IDF board examples): LCD SPI SCLK 5, MOSI 1, CS 2, DC 3, backlight 6;
I2C SDA 8 / SCL 7 with PCF8574 expander 0x38 (LCD reset, charge signal) and CST826 touch 0x15; battery on GPIO4.

Panel settings (usermod "ScalerPanel"): `controller`, `pairCode`, `wifiLink` as for the dial, plus `invert` and
`bgr` (panel colours, reboot) and `touchFix` (+1 mirror X, +2 mirror Y, +4 swap) in case touch and display do not match.

## Build

```
cp usermods/scaler_dial/platformio_override.ini platformio_override.ini
npm ci
pio run -e scaler_dial
```

The GitHub workflow `.github/workflows/scaler-dial.yml` builds the same environment on every push to `main`
and uploads the binaries as the artifact `scaler-dial-firmware`.

`WLED_DISABLE_ADALIGHT` is set, because the USB serial port is used for the link to the main controller.

## WLED setup

1. LED settings: one output of type **DDP RGB (network)**, length = number of WLED pixels (e.g. 300),
   address = the main controller (IP address or its mDNS name, e.g. `scaler`).
2. Segments, effects and presets as usual.

## Knob

The control mode is chosen in the main controller's web UI (Dial tab):

| Mode | Turn | Short press | Hold 1 s | Hold 3 s |
| --- | --- | --- | --- | --- |
| 1 | master brightness | choose slot (turn, press) | menu | – |
| 2 | choose slot, press to confirm | confirm | release: brightness (turn; press or 3 s back) | menu |
| 3 | switch slot directly | toggle slot / brightness (back after 3 s without turning) | – | menu |

While the knob is held on the home screen the ring fills up from the top (mode 1: up to the menu; mode 2: first up to
brightness, then a second time up to the menu; mode 3: up to the menu). In menus a 1 s hold goes back.
The ring is closed in the slot colour (over a logo only if "also with logo" is set); while the brightness changes it shows the value in the menu colour
(full circle at 100 %).

## Standalone operation (without the main controller)

Dial and panels can drive LEDs themselves: WLED supports several outputs at the same time, so a physical
WS281x output can run next to (or instead of) the DDP output to the main controller. When no main controller is
connected (8 s after boot, or 5 s after the link was lost) the unit controls its own WLED instance:

- **Dial:** turning changes the WLED brightness (ring gauge), a short press opens the list of WLED presets,
  turning scrolls, a second press applies the preset (a 1 s hold goes back). The home screen shows the name of the
  active preset; a 1 s hold opens the menu (on/off, presets, info, display).
- **Panels:** the home tiles are the WLED presets (tap = apply, the active preset is framed), the slider sets the
  WLED brightness and the button switches WLED on and off. The status dot is grey ("ohne Scaler").

When the main controller connects, the units switch back to the normal scaler screens. Standalone operation can be
switched off with the `standalone` setting. Up to 16 presets (ids 1..100) are shown.

### LED outputs

Configure them in WLED: *Config → LED Preferences → add output*, type WS281x/SK6812, GPIO as below.

| Unit | Connector | GPIO (output 1 / 2) |
| --- | --- | --- |
| Dial ONX2424G013 | J4, 2x4 pin header 2.54 mm | GPIO10 (pin 6) / GPIO11 (pin 5), GND pin 7 |
| Panel ONX3248G035 / ONX2432G028 | Grove UART1 connector (5 V, GND, IO13, IO12) | GPIO13 / GPIO12 |

Dial header J4 (ONX2424G013 schematic V1.0, 2025-11-11, page 4). Every IO has a 2.2 ohm series resistor and an
ESD diode on the board.

| Pin | Signal | Pin | Signal |
| --- | --- | --- | --- |
| 1 | USB D+ (GPIO20) – do not use | 2 | GPIO18 |
| 3 | USB D- (GPIO19) – do not use | 4 | GPIO17 |
| 5 | GPIO11 | 6 | GPIO10 |
| 7 | GND | 8 | VCC_SYS (5 V after the input diode) |

- GPIO17 / GPIO18 (pins 4 / 2) can be used as third and fourth output.
- The GPIOs have 3.3 V levels. Most WS2812B strips work with short wires; a level shifter (e.g. 74AHCT125 at 5 V)
  is recommended for reliable operation.
- Supply the LEDs separately with 5 V and connect GND of the LED supply with GND of the unit. Do not draw LED
  current from pin 8 / the Grove 5 V pin; pin 8 can however power the dial from the LED supply (it feeds the 3.3 V
  regulator behind the USB input diode).
- The 4-pin 1.25 mm connector J5 (VCC_SYS, TX0 = GPIO43, RX0 = GPIO44, GND) is not recommended for LEDs: the ROM
  boot log is sent on TX0 and makes the LEDs flicker at power-up.
- On the panels GPIO12/13 are the Grove UART1 pins; they are free because the panels use only the WLAN link.

## Logos and preview

- Each program slot of the main controller can have a logo (shown or hidden per slot) (PNG or JPG, 240x240, prepared in the main controller's
  web UI). The dial requests missing logos over USB and stores them as `/scl_<id>.img` in the WLED file system.
  A slot with a logo shows the logo instead of its name; the brightness ring is drawn on top.
- On request of the main controller the dial sends a compressed screenshot of its display, which the main
  controller's web UI shows as a live preview while the dial is connected.

## JSON API

`{"scaler":{"slot":2}}`, `{"scaler":{"bri":200}}` and `{"scaler":{"on":false}}` can be sent to `/json/state`
or stored in a preset (API command field). The dial forwards them to the main controller.

## Settings

| Key | Meaning |
| --- | --- |
| `enabled` | usermod on/off |
| `encDir` | `1` or `-1` to reverse the knob |
| `encCounts` | `4` (default) or `2` counts per detent |
| `wifiLink` | link over WLAN when USB is not connected (default on) |
| `controller` | host name or IP of the main controller (default `scaler`) |
| `pairCode` | pairing code from the main controller's web UI; empty = no WLAN link |
| `standalone` | without a main controller the unit controls WLED brightness and presets itself (default on) |

AI-assisted: this usermod was written with the help of an AI system (Claude).
