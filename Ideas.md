These are ideas for features. Should any of you be interested in pursuing any of the feature below, please feel free to do so. 

Kindly edit this wiki if you do come up with any new idea or with a feature!

I must mention that I am not sure about the feasibility of such ideas.

Apologies if some points have already been discarded or implemented.

Please, correct me if I wrote something which is not correct.

***

**Reception, Decoding and Displaying:**
- diagram containing all the steps the information go through from reception to being displayed/relayed.
.

**Signals received**
- Stratux acts in a similar fashion to an OGN ground station, but airborne. 
- It receives OGN "messages", decodes them locally and merge them into the data output.
.

**Traffic advisories:**
- Add support for a mini speaker and output of Radar page sound.
- Add support for a [mini display](https://flarm.com/wp-content/uploads/2016/07/PowerFLARM-Portable-ADS-B.jpg)  /   [led indicator](https://flarm.com/wp-content/uploads/2017/08/flarm-igc-enl.jpg) much like a FLARM [Or just use a SoftRF SkyView].
.

**Shutdown & Reboot:**
- support for a physical push switch (not to cut power, but to issue the shutdown command)
.

**Explanation/Help menus**
- Improve explanation/help menus, especially regarding EU-specific functions and toggle buttons action.
- what are those sources marked with only a letter "e"?
.

**Stat. page:**
- Useful/interesting to have access to some graphs regarding the Rpi status, particularly regarding Temperature and fan operation.
- Something along the line of either:
https://github.com/jprochazka/adsb-receiver/wiki/Performance-Graphs
https://github.com/XavierBerger/RPi-Monitor
.

**Multiple WiFi sticks** - [WiFi client mode](https://github.com/b3nn0/stratux/wiki/WiFi-client-mode)
 - Raspberry Pi as passthrough for Internet data + inject Stratux data
 - permanently add the function, better if toggled via the interface.