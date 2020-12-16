# WORK IN PROGRESS! THIS ARTICLE IS NOT FINISHED YET / NOT ALL FEATURES MENTIONED HERE ARE IMPLEMENTED YET

# Firmware choices
There are two major firmwares that are useful to use in combination with Stratux, which offer different advantages: [SoftRF](https://github.com/lyusupov/SoftRF) and [OGN-Tracker](https://github.com/pjalocha/esp32-ogn-tracker).

| | SoftRF | OGN-Tracker | Notes
|--|--|--|--
RX Capabilities | Choose one of Legacy, FANET, PilotAware, OGNTP | OGNTP | This assists the 868Mhz SDR. Range of the T-Beam is quite limited, so this is not an important factor for Stratux
TX Capabilities | Choose one of Legacy, FANET, PilotAware, OGNTP | OGNTP and PilotAware in parallel
GPS Capabilities | 1 Hz, static configuration | 10 Hz, free configuration | This is especially important for AHRS. Using 1Hz SoftRF will drastically decrease AHRS performance in Stratux. Additionally, Stratux can configure the OGN-Tracker to use all major satellite systems if the hardware supports it (GPS+Glonass+Galileo including SBAS).
Stratux support  | Limited, Stratux uses GPS Data and received traffic | Extendend, Stratux web interface allows configuration of OGN Tracker (device address, transmitted pilot name, aircraft type, ...), Stratux will automatically exclude your ID from traffic reports, etc.


For use with Stratux, we recommend OGN-Tracker firmware, as it is well integrated and doesn't break the AHRS functionality (Note: You CAN NOT verify this on the ground. The GPS is mainly a factor for AHRS when airborne. On the ground, all looks good, but in the air, the 1Hz GPS configuration of SoftRF will not be enough).

SoftRF usually comes preinstalled on your T-Beam, but you might still want to consider updating the firmware - see below.

# Installing/Updating OGN-Tracker Firmware
As of Stratux Europe Edition version eu022, we provide pre-built OGN-Tracker firmware binaries with each Stratux release.
Check which version of the T-Beam you have.On the front side of the PCB, there should be a small text, e.g. TT22_V1.1 or TT22_V07. Verify which version you have
Head to [the latest release](https://github.com/b3nn0/stratux/releases/latest) and download the file esp32-ogn-tracker-bin-10+.zip if you have version 1.0 or later, or esp32-ogn-tracker-bin-07.zip if you have an older T-Beam version.

### Flashing from Windows
1. Go to https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers to download the CP210x USB to UART bridge driver and install it ("Universal Windows Driver")
2. Go to https://www.espressif.com/en/support/download/other-tools and download the "Flash Download Tools" and extract the package
3. Extract the esp32-ogn-tracker-bin*.zip file
4. Make sure your T-Beam is plugged in via USB
5. Run the flash download tool. When asked, select "Developer mode" and "ESP32 DownloadTool"
6. Fill in the fields as shown in the screenshot. Make sure to **select the correct COM port in the bottom right**
7. Now click "ERASE" to clear the T-Beam's firmware and wait for the status indicator to show "FINISH"
8. Hit the "START" button to flash the firmware and wait until the progress bar is filled up.
![esp32download](https://user-images.githubusercontent.com/1858945/102334576-1fb8a580-3f8f-11eb-9f8a-1f40a91c1888.png)

You can now unplug your T-Beam and connect it to your Stratux.


### Flashing from Linux or your Stratux via ssh
1. Make sure your T-Beam is plugged in via USB
2. You have to be root to flash the firmware, run `sudo -s`
3. Extract the zip package `unzip esp32-ogn-tracker-bin*.zip`
4. If you are flashing directly from your Stratux, make sure that the Stratux process is stopped by running `stxstop`
5. run `source flash_USB0.sh` to flash the firmware
6. If you are flashing directly from your Stratux, start the Stratux process again by running `stxstart`

# Installing/Updating SoftRF
Refer to [here](https://github.com/lyusupov/SoftRF/releases) and [here](https://github.com/lyusupov/SoftRF/blob/master/software/firmware/binaries/README.md#esp32) for downloads and flashing instructions. 
