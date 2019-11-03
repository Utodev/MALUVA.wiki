Maluva is a DAAD extension which can be loaded so DAAD has new features not included in the original interpreters. Maluva supports different features, and most of them are supported by all the 8 bit targets DAAD supports. In some cases, a specific feature is not suported by Maluva for a given target, cause that target already supported that feature natively.

## Which functions are provided by Maluva?

* Maluva can load raster graphics directly from floppy or hard drive, so you can make better pictures than those vectorial graphics used in the 80s, and also save the RAM those vectorial graphics were using, so you can develope larger adventures. This function is named XPICTURE.

* Maluva can load and save the game status to floppy or hard disk. These functions are named XSAVE and XLOAD.

* Maluva can load messages (text) directly from disk, what would allow you to create large games with more text, and not be limited to the amount of text fitting in memory. This function is called XMES and/or XMESSAGE (like the normal messages are called via MES or XMESSAGE condacts).

## Which functions are implemented for each platform?

|          | Spectrum ESXDOS | Spectrum +3 |   CPC  |   C64  | MSX | Spectrum  Next |   PCW  |
|----------|:---------------:|:-----------:|:------:|:------:|:---:|:--------------:|:------:|
| XPICTURE |       Yes       |     Yes     |   Yes  |   Yes  | Yes |       Yes      | Native |
| XSAVE    |       Yes       |     Yes     | Native | Native | Yes |       Yes      | Native |
| XLOAD    |       Yes       |     Yes     | Native | Native | Yes |       Yes      | Native |
| XMESSAGE |       Yes       |     Yes     |   Yes  |   Yes  | Yes |       Yes      |   No   |

## Using Maluva

You can use Maluva with old DC compiler, but it's much better if you use it with the new compiler: [DRC](https://github.com/Utodev/DRC)

Once you have DRC working, you can add Maluva as first line, before the /CTL section, in the DSF file:

`
#extern "MLV_CPC.BIN"
/CTL
`
Please notice you have to use the proper BIN filefor each target. For instance in the example above the CPC version of Maluva is being used. You can of course use #ifdef to determine which version you load depending on target machine.

For old DC compiler, you have to add Maluva just after the /CTL section title:

`
/CTL
#extern MLV_CPC.BIN
`

Once you have Maluva included, you can use the maluva function in the processes, check below how to use each function:

* [[Using Maluva Functions with DRC]]
* [[Using Maluva Functions with old DC compiler]]