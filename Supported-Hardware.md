This table lists hardware that is required or recommended to build a Stratux.
Note that in some cases, "recommended" hardware can be replaced with something else that has the same features.
E.g. the "U-Blox GPS" can be replaced with a TTGO T-Beam with SoftRF or ESP32-OGN-Tracker firmware.

| Hardware                                                    | Priority                  | Purpose                                                                                                                                                                                |
|-------------------------------------------------------------|---------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Raspberry PI 3B/3B+/4B                                      | Required                  | Runs the Stratux software                                                                                                                                                              |
| RTL-SDR dongle (e.g. Stratux v2 radio, NooElect NESDR, ...) | 1 required, 2 recommended<sup>1</sup> | Receives aircraft on ADS-B or 868Mhz protocols (one required for each frequency band)                                                                                                 |
| Stratux AHRS module                                         | Recommended               | Serves as a barometric altitude source and brings AHRS functionality and fan speed control                                                                                             |
| U-Blox based GPS module                                     | Recommended               | Provides high quality positioning. Alternatively, use a different GPS source as described below                                                                                        |
| Stratux UAT Radio                                           | Optional                  | Can be used for UAT traffic/weather reception, which is not very widespread in Europe                                                                                                  |
| BMP280 pressure sensor                                      | Optional                  | Can replace the AHRS module if no AHRS or fan control is wanted                                                                                                                        |
| TTGO T-Motion                                               | Optional                  | Usually preloaded with SoftRF. Can replace the GPS and also send and receive one 868Mhz based protocol, such as OGNTP, PilotAware, ... If equipped with BMP280, can also replace AHRS module for pressure information |
| TTGO T-Beam                                                 | Optional                  | Same as T-Motion. Additionally, you can flash the ESP32-OGN-Tracker software for even better OGNTP support                                                                             |


Generally, it is highly recommended to get two RTLSDRs and the AHRS module. As the latter is sometimes hard to get, you might want to consider using a BMP280 sensor instead. Read [here](https://github.com/b3nn0/stratux/wiki/Altitudes-in-Stratux-EU) to find out why a barometric pressure sensor is highly recommended.

<sup>1</sup> Especially for 868Mhz reception, it is crucial that your SDRs are PPM-calibrated. This is usually the case when purchasing SDRs that are advertised as Stratux-compatible. If you are familiar with the Linux/RaspberryPI shell, you can also do the calibration yourself. To do so, connect only one SDR, then connect via SSH and run
```
stxstop
kal -d 0 -s GSM900
```
Now wait a bit until you see at least one channel listed and then cancel with Ctrl+C. It will look like this:
`chan: 3 (935.6MHz - 14.465kHz)  power: 265372.99`
Now run
```
kal -d 0 -c 3
```
Where 3 is to be replaced with the respective channel number. After a short while, you should see the PPM correction: `average absolute error: 17.983 ppm`
To save this correction value, run
```
rtl_eeprom -d 0 -s stx:1090:18
```
Replace 1090 with 868 or 978 for the respective band and 18 with the (rounded) measured PPM value, then
```
stxstart
```
