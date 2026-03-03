# Updating Stratux Software

## Full Image Re-flash (recommended for major version upgrades)

The most reliable way to update Stratux is to re-flash the SD card with the latest image.
This is required when upgrading between major versions (e.g. v1.x → v2.x).

1. Download the latest image from [Releases](https://github.com/stratux/stratux/releases).
   The file will be named something like `image_2026-03-02-stratux-lite.zip`.
2. Write it to your SD card using [Raspberry Pi Imager](https://www.raspberrypi.com/software/)
   (recommended — handles unzipping automatically), or Balena Etcher.
3. Before re-flashing, back up your settings by copying `stratux.conf` from the boot
   partition of the old SD card. After flashing, copy it back to the new card to restore
   your configuration.

---

## Minor Updates: .deb Package (v2.0 and later)

Starting with v2.0, Stratux releases include a `.deb` package alongside the full image.
This is the preferred update method for minor version upgrades going forward —
no re-flashing required.

**How it will work (once fully supported):**

1. Download the `.deb` file from [Releases](https://github.com/stratux/stratux/releases)
   (e.g. `stratux-2.0-pre5-arm64.deb`).
2. Plug the SD card into a computer and open the boot partition (FAT32, mounts automatically).
3. Create a folder called `StratuxUpdates` on the boot partition if it doesn't exist.
4. Copy the `.deb` file into `StratuxUpdates/`.
5. Eject the card, reinsert into the Pi, and power on.
   Stratux will detect the package, install it, and reboot automatically.

> **Note:** The `.deb` drop-and-update mechanism is not yet fully functional in the current
> release. A fix has been submitted ([PR #421](https://github.com/stratux/stratux/pull/421))
> and will be included in a future release. In the meantime, use the full image re-flash method.

---

## Legacy: .sh Script Updates (v1.x only)

Prior to v2.0, small updates were distributed as `.sh` script files. These are no longer
being produced for v2.0 and later. The information below applies to v1.x installations only.

Stratux `.sh` updates could be applied in three ways:

1. Auto-update via an EFB (WingX or Aerovie).
2. Download an `.sh` update from Releases, then upload via the web interface
   (`http://192.168.10.1/` → Settings → System Update File → Install).
   *Note: Cannot be done from iOS devices.*
3. Copy the `.sh` file into a folder called `StratuxUpdates` on the boot partition of the
   SD card. The update runs automatically on the next boot.