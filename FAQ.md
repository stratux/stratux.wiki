Hi! Please use your browser's search functionality to explore this page. Search for things like 'AHRS' or 'ForeFlight' or 'SDR' to get to the rough location of your question.

## What version of Raspberry Pi is Stratux supported on?

The image files located here are designed for the Raspberry pi 3B. The 2B is no longer supported, last functional release is [v023](https://github.com/stratux/stratux/releases/tag/v1.6r1-eu023) which is the last version before switching to 64 bit. The 2B will require a wifi adapter explicitly compatible with the Raspberry Pi (not just linux).

The 3B+/4B/5B will work with the latest versions of Stratux however they consume more power than the 3B. 

## How do I power this thing

Because Stratux uses a Raspberry pit the power is fed in via a USB plug. Older pi's use micro USB while newer ones support USB-C.

Most people power it using a USB battery or from ships power via a power supply adapter to provide the 5 volts required.

Buy a good quality battery that can supply at least 2.1 A. For capacity a normal build uses ~1A so you will need ~1 Ah of capacity for 
every hour of runtime you would like.

_Buy a good cable from a reputable brand._

## How do I view Stratux status? How do I change Stratux settings?

Visit the status page by connecting to the Stratux Wifi hotspot and visiting http://192.168.10.1 in a browser. You can view status (traffic, weather, GPS, AHRS) and change configurations.

## My Stratux is powered on but I cannot see the Stratux wifi network.

Check that your Stratux has a good power supply. If the red led on the pi is blinking or off it indicates that it is seeing low voltage. Try a different power supply or cable to correct this. 

If you have a good power supply and the green led is off or blinking this generally indicates a software problem has occurred that prevents your Stratux from fully booting. 

The easy way to correct this is to reload the software by re imaging the SD card. If you are familiar with Linux you can connect to a monitor and see what is causing the problem.

To re image your SD card you will need to download an image file usually it will look like this "[stratux-v1.6r1-eu028-32d5e58b-us.img.zip](https://github.com/stratux/stratux/releases/download/v1.6r1-eu28-us/stratux-v1.6r1-eu028-32d5e58b-us.img.zip)". This file is a .img file that has been compressed as a .zip file. You will need to extract the .img file from the .zip file and then you can write it to your SD card with the appropriate software for your computer ([Raspberry Pi Imager](https://www.raspberrypi.com/software/) (recommended, available for Windows/Mac/Linux and handles unzipping automatically), or Balena Etcher.)

You can find the latest software images here. 
https://github.com/stratux/stratux/releases

Here is a youtube video that shows the entire process. The links to Stratux.me are no longer valid but all they did was link to the location listed above. 

https://www.youtube.com/watch?v=fJmMdIvb8zE

## Why does this software say EU when I am in the US. 

As of Version 2.0 this section has become less relevant as the software asks you which region you are in and sets things up accordingly.

The initial software was mostly written for the US market by [Chris Young](https://github.com/cyoung/). Over time he felt that the software was where it needed to be and no longer felt the need to update it. In the meantime [B3nn0](https://github.com/b3nn0) a software developer from Europe made his own branch that included extra features specific to the EU use case such as OGN reception/transmission. He also worked away at other improvements to the base software. Over time this branch became the main source of newer software updates. 

All of the releases of the EU version include the same base functionality required in the US. The only difference is the settings which tell the software which frequencies to use. So whenever a new software release comes out it also included a version appended with -US, the only difference being the default settings. You can use which ever version you would like and change the settings as appropriate for your use case.

## Sometimes I see a traffic target that is following close behind me.

This is known as a TIS-B shadow. It is caused by you flying into the hockey puck of an ADS-B out equipped aircraft. That aircraft lights up the ground towers and your radar return is uplinked so that they can see your non-equipped aircraft. What you are seeing is your own radar return that is slightly delayed. 

This is a common problem of all ADS-B in only equipped aircraft. If your aircraft only has a mode-C transponder then it is not possible to hide these targets.  If you have ADS-B out the filtering is automatic. If you have a mode-S transponder then you can look up your mode-s code in the FAA registry and enter it into the settings tab of the web interface.

## How do I update the software?

There are currently two ways to update Stratux. You can re image your SD card from an image or do a small update via .sh file.

To re image your SD card you will need to download an image file usually it will look like this "stratux-v1.3b3-74909ada85.img.zip". This file is a .img file that has been compressed as a .zip file. You will need to extract the .img file from the .zip file and then you can write it to your SD card with the appropriate software for your computer ([Raspberry Pi Imager](https://www.raspberrypi.com/software/) (recommended, available for Windows/Mac/Linux and handles unzipping automatically), or Balena Etcher.)

The other method often used for small updates is the .sh file. These small files contain a script along with the files that have been changed. You cannot install a .sh file from a device running iOS so you will need a computer running Windows or macOS to do this. You download the .sh update file and then connect to your Stratux web interface. You then go to settings and you will see a place to select a system update file, you select the .sh file you downloaded earlier and then select install system update file. Stratux will prompt you to wait 60 seconds and then to reconnect. 

A photographic guide to the .sh update process is here. 

http://imgur.com/a/sKsjt

Sometimes after doing system updates the firmware version will appear to stay the same and this can be due to web browser caching. Check on a different web browser to confirm the update.

## I read that I need to shut down the software before powering it off to prevent SD card corruption

This is a thing of the past, most people simply unplug the power. Newer versions of Stratux implement a [read only file system.](https://github.com/stratux/stratux/wiki/Read-only-filesystem)

However if you still feel the need or want to reboot it you can make links to do it. [Shutdown/reboot links](https://github.com/stratux/stratux/wiki/Shutdown-link-on--iOS-or-Android-home-screen)


## What GPS should I use?

The currently recommended unit is the remote-mounted [VK-162](https://www.amazon.com/Stratux-Vk-162-Remote-Mount-USB/dp/B01EROIUEW) or the internally mounted [GPYes](https://www.amazon.com/gp/product/B0716BK5NT). They are both the same internally and the only difference is the USB cable length. An externally mounted GPS will always get a better signal than an internal one so the choice is between portability or accuracy. The internal GPYes will get more than enough accuracy to drive AHRS. 

## Is AHRS working? Can I use Stratux to power [my EFB]'s synthetic vision?

If you have a Stratux AHRS module connected, yes, full AHRS is working (as of software release 1.4r1).  See the [AHRS FAQ](https://github.com/stratux/stratux/wiki/All-About-AHRS).  If you don't have an MPU-9250 connected, Stratux will output a GPS-based pseudo-AHRS.  Either method will power synthetic vision but support for this is up to the EFB vendor.

## I have two SDRs and used tuned antennas.  How do I ensure Stratux uses the correct SDR for the antenna hooked up to it?

If you buy a radio kit from the Stratux store this is done for you. If you want to use two random SDR's they can be programmed via this script. See [SDR Serials](https://github.com/stratux/stratux/wiki/SDR-Serials)

## I have dual SDRs.  My EFB says that all of the displayed traffic is from 978 MHz UAT, but the Stratux web interface is showing no 978 MHz UAT messages and a whole bunch of 1090 MHz ES messages.  What's up?

This is a known issue.  Stratux reports all traffic as coming from UAT.  If you turn on traffic source identification in the settings tab it will prepend call signs with either u or e depending on the source (UAT or ES, respectively). 

## How can I contribute to the project?

Check out the document on [Developing](https://github.com/stratux/stratux/wiki/Developing-Stratux).

## I found a bug. How do I report it?

Please report it on the [issues](https://github.com/stratux/stratux/issues) page, including a bug report template. You're welcome to post bug reports on Reddit, or discord, but they're more likely to get looked at if you also create an issue on GitHub.