The Map page on the Stratux web interface allows online maps, as well as a low-resolution OpenStreetMap layer, which ships directly with the Stratux image.
As of Stratux EU version 025, you can additionally install more mapdata. We offer pre-prepared map packs:
- OpenFlightMaps Europe (not all countries yet) (~700 MiB)
- VFR Sectional Charts US (~4.9 GiB)

Please not that these maps only exist for the looks and a quick overview. they **MAY NOT BE USED FOR NAVIGATION**. The map files are **not updated on a regular basis!**

# Installing one of the provided map packs
1. Connect your Stratux to the internet
2. Use ssh to connect to the Stratux (username: pi, password: raspberry). Then run these commands (Note: this has changed slightly in version eu026):
```
sudo -s
cd /overlay/robase/opt/stratux/mapdata
./download_mapdata.sh
```
You will now be asked which map packs you want to download. When done, refresh the map page on your Stratux and you should see the new layers being offered in the layer chooser.
If you receive errors about not having an internet connection, even though you connected the LAN cable, run
`sudo dhclient eth0` to make sure your Pi receives an IP Address from your router - it sometimes doesn't seem to do that by itself.

![grafik](https://user-images.githubusercontent.com/1858945/120117243-6d674a00-c18c-11eb-89bd-298dd55293d4.png)


# Debugging Certificate Error
If you see and error that current certificate is not trusted, please run the below first, then continue with the steps shown above:
![How to fix Stratux OpenFlightMaps certificate error](https://dross.net/aviation/wp-content/uploads/2022/09/stratux-open-flight-maps-certificate-error.png)
```
systemctl start systemd-timesyncd
systemctl stop systemd-timesyncd
```

# Installing additional/custom map packs
Stratux uses the very common "mbtiles" format to store map data. There are a lot of sources for prebuilt mbtiles archives.
If you have such an archive, simply place them in the directory `/overlay/robase/opt/stratux/mapdata` and Stratux should automatically pick them up (either enable "persistent logging first" or run `overlayctl unlock` to unlock temporarily - and `overlayctl lock` once you are done).

**IMPORTANT**: As of version eu026, you will first have to either enable "Persistent logging" in the web interface, or run "overlayctl unlock" to make sure this directory is writable.

![enable persistent logging first](https://dross.net/aviation/wp-content/uploads/2021/10/Stratux-persistent-logging.jpg)

You can of course also build your own archives, but that's a more advanced topic that you will have to figure out yourself.