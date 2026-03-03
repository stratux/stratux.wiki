# Serial Data Output for EFIS Systems

Stratux can output traffic and GPS data over a serial connection to EFIS systems that support serial input. Two protocols are available:

| Protocol | Interface string to program | Typical use |
|---|---|---|
| GDL90 | `Stratux Serialout` | Dynon SkyView, Advanced Flight Systems, some Garmin units |
| FLARM-NMEA | `Stratux Serialout NMEA` | SkyDemon, XCSoar, LX Nav, most glider instruments |

Check your EFIS documentation to confirm which protocol and baud rate it expects.

---

## Hardware Options

### Option 1: USB Serial Adapter (most common)

A USB-to-serial adapter programmed with the correct interface string is the standard approach. Any adapter based on the **CP2102** (Silicon Labs) chipset will work. Pre-programmed adapters are available from the Stratux store: [https://www.amazon.com/dp/B01N7RNFRJ/](https://www.amazon.com/dp/B01N7RNFRJ/)

**Voltage levels:** Check your EFIS serial input specification before choosing an adapter. Some EFIS units require full RS-232 voltage levels (±12–15V); others accept TTL (3.3V or 5V). Make sure your adapter matches.

**USB port note:** The USB ports on the Raspberry Pi are close together. If you are using an internal GPS and two SDR dongles, there may not be a free port. Most users pursuing serial output use an externally mounted GPS to free up a USB port, or use the I²C option below.

#### Programming the adapter

**On Linux / Raspberry Pi:**

The [cp210x-cfg](http://github.com/DiUS/cp210x-cfg) utility can program the adapter directly on the Pi:

```bash
sudo ./cp210x-cfg -N "Stratux Serialout"
# or for FLARM-NMEA:
sudo ./cp210x-cfg -N "Stratux Serialout NMEA"
```

**On Windows:**

Download and install the SiLabs CP210x customization utility from:
[https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers)

Run `CP21xxCustomizationUtility.exe`, edit the Product Description field, and click "Program Device."

#### Wiring

On the adapter, connect:
- **232T** → serial input on your EFIS
- **GND** → system ground

Switch settings (for the standard CP2102 adapter from the Stratux store):
- Switch 1: **ON**
- Switch 2: **OFF**
- The switch marked `232-285` should be towards the edge of the board.

---

### Option 2: I²C Serial Adapter (SC16IS752)

If all USB ports are occupied (e.g. GPS + dual SDRs), you can add serial output via an **SC16IS752** I²C-to-dual-UART bridge chip. Stratux automatically detects this chip on the I²C bus and exposes it as:

- `/dev/serialout_nmea1` — first UART (FLARM-NMEA output)
- `/dev/serialout_nmea2` — second UART (FLARM-NMEA output)

No USB port or interface string programming is required — Stratux identifies the chip by its I²C address. Connect the SC16IS752 breakout board to the Raspberry Pi I²C pins (SDA/SCL/VCC/GND) and wire the UART TX and GND pins to your EFIS serial input.

---

## Baud Rate

Stratux defaults to **38400 baud** for newly detected serial outputs. Set the baud rate in the Stratux web interface (Settings page) to match what your EFIS expects. Once basic communication is confirmed, increase to the highest rate your EFIS supports for best performance.