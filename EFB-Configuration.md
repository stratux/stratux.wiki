Stratux Europe Edition supports two different protocols to connect to EFBs: GDL90 and Flarm-NMEA.
Different EFBs have different qualities in their implementation. This page is intended to provide experiences with different EFBs and how they need to be configured to work as good as possible with Stratux Europe Edition. Other configurations are possible, this is just what experience has shown to work best.
These settings apply as of 1.5b2-eu010.

# SkyDemon
### Stratux config
- GDL90 MSL Altitude - disable
- IP Address - 192.168.1.1
- SkyDemon disconnect workaround - enable

### SkyDemon config
- Thirdparty devices -> Flarm via Airconnect
- Alternatively, use GDL90 protocol, but Flarm-NMEA has better support for bearingless targets.

# Foreflight
- GDL90 MSL Altitude - disable

# Flymap
### Stratux config
- IP Address - 192.168.1.1
### Flymap config
- Menu -> Flarm, activate Flarm

# Sky-Map
TODO

# Garmin Pilot
not supported