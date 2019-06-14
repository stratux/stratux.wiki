# RaspberryPI 3 b+ support

## HIGHLY EXPERIMENTAL
The downloadable image can NOT run on the b+ yet. This page is mainly intended for documenting my testing

## HowTo
Debian 8.0 Jessie (which is used for original Stratux) is not supported on the b+ any more. Therefore, we need to update to debian stretch (soon buster? when will it appear?).
There is a script in the image/ directory to generate a Stratux image based on Stretch, which seems to work fine for now.

### Considerations:
Does the Shielding on the b+ chips help? Afaik it is meant to emit less EMI?
- 1090 reception seems to be equal. Manufacturing differences between SDRs seem to make much more of a difference
- TODO: Need to check if there are distortions caused by the b+ on any radio channels

Should we enable 802.11ac on the hotspot? Is it stable? Will need a different Config?
- Wifi quality is equally bad on ac; SkyDemon shows the same type of disconnects. AC config will not work on old raspi, so likely not worth.

UDEV Rule to always priorize Edimax stick if present [also for b model]?
- Seems to work good. Device naming not always stable without

Wifi Stability (SkyDemon?)
- Same as with b

Compare power consumption
Tested with GPS, 2*SDR, AHRS, fan running on 3.3v pins, lots of demo traffic, some real traffic
- b consomution: 0.9-1.2A @ 5.18v
- b+ consumption: Usually 1.1-1.3A @ 5.18v -> approx. 15% higher

Fancontrol
- Seems to work equally good as on the b

OLED support working? Who can test?



### Conclusions:
- We might want to support the b+ because it seems to work well when using a current Raspbian base image
- Switching to it is not worth it. No real advantages, but more energy consumption