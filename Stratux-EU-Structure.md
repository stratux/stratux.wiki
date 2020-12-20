Stratux EU receives data from the following systems:

* Mode S (no position - bearingless only)

* 1090 MHz ADS-B ES

* 978 MHz UAT ground stations (if enabled, TIS-B + FIS-B Wx, selected regions only, require a 3rd SDR)

* OGN

For the 868Mhz segment, Stratux EU acts in a similar fashion to an OGN ground station, but airborne, decoding the "messages" locally.

It receives any of the relevant protocols on 868Mhz, including everything that OGN receives.

See the OGN project page for more details.

While PilotAware's OGN-R system can be used as an additional source (if your Stratux also transmits PilotAware), it is not the primary means of reception.

![Stratux EU diagram - v2](https://user-images.githubusercontent.com/60190549/94661904-f1201c80-0307-11eb-9d8d-3af2020583a8.png)
