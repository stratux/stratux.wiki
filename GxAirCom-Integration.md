(Under development)

Stratux comes with with GxAirCom integration that allows you to become FLARM-equipped. You will both be able to receive FLARM and send FLARM-compatible information.

You need to have a Stratux connected with one of the T-Beams supported by [GXAirCom](https://github.com/gereic/GXAirCom). Hoever we use a slightly modified version of GxAirCom and Stratux comes with a release of that.

If you are familiar with the OGN tracker you are familiar with the procedure as mentioned here [OGN Tracker](https://github.com/stratux/stratux/wiki/Build-example-3:-Include-transmission-capabilities,-so-others-can-see-you-as-well).
The procedure to flash your T-Beam are mention on [this page](https://github.com/stratux/stratux/wiki/TTGO-T-Beam-Firmware-for-Stratux)

# Stratux Configuration.

There are two ways how to configure your GxAirCom together with stratux.

* ICAO : Use this if your airplane is equipped with a mode-s transponder. In this case, the Tracker Address is the same as your mode-s address
* FLARM : If you do not have mode-s transponder (rare but possible) then you can use the default value as found by Stratux 

Example configuration for a plane with a Mode-s transponder:

<img width="739" alt="image" src="https://github.com/stratux/stratux/assets/720814/ee96f694-f27c-4e31-9e9b-668858fec476">
 

# Troubleshooting
We have seen a few cases where the GxAirCOm won't always boot up. To start trouble shooting you need to connect to GxAirCom over WiFi. See [this page](https://github.com/gereic/GXAirCom/wiki/Upgrading---updating-the-firmware-using-the-internal-web-interface-and-a-cellphone#1-first-you-need-to-download-the-latest-version) on how to do this, however _do not use the version mentioned on that page._ 

## Validate if gxAirCom is communicating:
For Stratux to configure the GxAirCom device it takes up to 2 minutes to correctly configure the device and validate it is working. In the end of the process you should be presented with this screen:

<img width="640" alt="image" src="https://github.com/stratux/stratux/assets/720814/5e19c342-316a-4e7d-af29-e49941b753f7">

## Validate Stratux version
Head over to the [Info](http://192.168.4.1/info.html)

Validate that:
* It you have a stratux version: eu029 or newer
* Validate you selected the t-beam you have

![image](https://github.com/stratux/stratux/assets/720814/1fae15f1-c61a-479c-b6a8-4fb56e8a2c1f)

## Validate GPS reception
Go to the [info page](http://192.168.4.1/info.html) and see if the T-Beam receives any satellites:

![image](https://github.com/stratux/stratux/assets/720814/25cf586b-54dc-48c2-b31d-01392c0dae86)

If you see satellites then your T-Beam version is correctly identified.


## Still no GPS? 
Sometimes when you have been playing around with your T-Beam, the GPS is in the wrong state. Resetting might help.

Ensure the output is set to Serial, then click on config GPS. When done, click 'Saving Config and Restart' at the bottom of the page

![image](https://github.com/stratux/stratux/assets/720814/d7edd59c-cb5b-462e-beae-81bd94862350)





