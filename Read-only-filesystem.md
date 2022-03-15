Since Stratux Europe Edition 1.6r1-eu026, the root ext4 partition is mounted as read-only to _/overlay/robase_ and overlayfs is used to create a 250MB in-memory file system overlay, which is then mounted as _/_.

This means that **any changes made to the root filesystem will be lost on reboot**. No writing to the Micro SD card will happen by default.

To make this possible, the stratux.conf file was moved to _/boot_ so it will remain editable. In case more low-level settings are changed (e.g. network), the _/overlay/robase_ partition will be automatically remounted rw, then the settings will be written, synced and mounted back to read-only.

If you do not want all of this, you can disable all of this completely by enabling this toggle in the settings page:

open the [Stratux web interface](http://192.168.10.1/) > Settings > [Diagnostics](http://192.168.10.1/#/settings)

![Persistent logging](https://user-images.githubusercontent.com/1858945/132089698-c47b5fa4-145a-4d91-bbd7-9147c7928eaf.png)

(Users of the US version first have to enable the advanced settings by rapidly clicking the Version number on the top of the Status page 7 times.)

After a reboot, the partitions will be mounted as in earlier versions.
To temporarily remount _/overlay/robase_ as read-write, you can use `overlayctl unlock` and `overlayctl lock` commands.

To make permanent changes to e.g. the interface config file, you need to change _/overlay/robase/etc/network/interfaces_ instead of _/etc/network/interfaces_.