Maluva is a DAAD extension which can be loaded so DAAD has new features not included in the original interpreters. Maluva supports different features, and most of them are supported by all the 8 bit targets DAAD supports. In some cases, a specific feature is not suported by Maluva for a given target, cause that target already supported that feature natively.

Which functions are provided by Maluva?

* Maluva can load raster graphics directly from floppy or hard drive, so you can make better pictures than those vectorial graphics used in the 80s, and also save the RAM those vectorial graphics were using, so you can develope larger adventures. This function is named XPICTURE.

* Maluva can load and save the game status to floppy or hard disk. These functions are named XSAVE and XLOAD.

* Maluva can load messages (text) directly from disk, what would allow you to create large games with more text, and not be limited to the amount of text fitting in memory. This function is called XMES and/or XMESSAGE (like the normal messages are called via MES or XMESSAGE condacts).

Which functions are implemented for each platform?

|          | ZX Spectrum ESXDOS | ZX Spectrum +3 | Amstrad CPC | Commodore 64 | MSX | ZX Spectrum  Next | Amstrad PCW |
|----------|:------------------:|:--------------:|:-----------:|:------------:|:---:|:-----------------:|:-----------:|
| XPICTURE |          X         |        X       |             |              |     |                   |             |
| XSAVE    |          X         |        X       |             |              |     |                   |             |
| XLOAD    |          X         |        X       |             |              |     |                   |             |
| XMESSAGE |          X         |        X       |             |              |     |                   |             |

