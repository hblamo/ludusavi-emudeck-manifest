# ludusavi-emudeck-manifest
Additional [Ludusavi](https://github.com/mtkennerly/ludusavi) manifest for finding save location of emulators based on information on the [emudeck wiki.](https://emudeck.github.io/save-management/steamos/save-management/)

## How To Us:

### 1. Add manifest to Ludusavi

You can add the manifest in the "other" tab and adding the new manifest to the list.

Link to add: https://raw.githubusercontent.com/hblamo/ludusavi-emudeck-manifest/main/manifest.yml



### 2. Update roots (if needed)

If you've installed Emudeck on a seperate drive (or SD card), you'll want to make sure that drive is configured as a "home folder" in Ludusavi. I just duplicated my SD card location. So I had 2, one configured as a steam drive and one configured as a home folder.


## Windows

On Windows, EmuDeck installs emulators to `%APPDATA%\EmuDeck\Emulators` and links their save folders into `Emulation\saves`. Most entries use those links, so they work whichever drive the Emulation folder is on.

MAME, melonDS, mGBA, RPCS3, ScummVM, Vita3K and Xemu keep their saves only inside the Emulation folder. For those, add the folder that contains `Emulation` (for example `D:\`) as a "Home folder" root, as in step 2.

Ryujinx is only found in EmuDeck's portable setup (`Ryujinx\portable`). If yours uses `%APPDATA%\Ryujinx`, Ludusavi's main manifest already covers it.
