# ludusavi-emudeck-manifest
Additional [Ludusavi](https://github.com/mtkennerly/ludusavi) manifest for finding save location of emulators based on information on the [emudeck wiki.](https://emudeck.github.io/save-management/steamos/save-management/)

## How To Us:

### 1. Add manifest to Ludusavi

You can add the manifest in the "other" tab and adding the new manifest to the list.

Link to add: https://raw.githubusercontent.com/hblamo/ludusavi-emudeck-manifest/main/manifest.yml



### 2. Update roots (if needed)

If you've installed Emudeck on a seperate drive (or SD card), you'll want to make sure that drive is configured as a "home folder" in Ludusavi. I just duplicated my SD card location. So I had 2, one configured as a steam drive and one configured as a home folder.


## Known issues:

Windows is only set up for PCSX2 so far. EmuDeck on Windows installs PCSX2 to `%APPDATA%\EmuDeck\Emulators\PCSX2-Qt`, where `memcards` and `sstates` are junctions into `Emulation\saves\pcsx2`. Ludusavi follows them, so no extra root is needed. Other emulators on Windows still need entries; PRs welcome.
