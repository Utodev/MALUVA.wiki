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

Although it's possible to use Maluva - at least partially - with old DC compiler, it's much better if you use it with the new compiler: [DRC](https://github.com/Utodev/DRC)

Once you have DRC working, you can add Maluva as first line, before the /CTL section, in the DSF file:

```
#extern "MLV_CPC.BIN"
/CTL
```

Please notice you have to use the proper BIN filefor each target. For instance in the example above the CPC version of Maluva is being used. You can of course use #ifdef to determine which version you load depending on target machine.

Once you have Maluva included, you can use the maluva function in the processes, check below how to use each function:

## Using Maluva Functions with DRC

### Function 0 : XPICTURE

DRC soporta el condacto directamente:

`XPICTURE <picno>`

You can of course use indirection in that parameter, for instance use this call to load the picture whose number is the current location number:

`XPICTURE @38`

You can also use it directly to load a specific picture:

`XPICTURE 112`

The picture files should be available in the disk where the game is saved, and their file name should be in the following format:

`nnn.ext`

Where nnn is the picture number with three digits (i.e. 001, 067 or 212) and ext depends on target:

* ZXS: for ZX Spectrum +3 or ESXDOS (001.ZXS, 067.ZXS, 212.ZXS)
* NXT: for ZX Spectrum Next (001.NXT, 067.NXT, 212.NXT)
* MSX: for MSX (001.MSX, 067.MSX, 212.MSX)
* CPC: for CPC (001.CPC, 067.CPC, 212.CPC)
* 64: for Commodore 64. Important note: Commodore 64 files should not have the dot to separate number and extension (00164, 06764 and 212).

To create the files required you should use [[SC2DAAD]] utility, avaliable in the Maluva package.

Please notice DRC would convert XPICTURE calls into PICTURE calls when the target platform does support raster graphics natively.

### Function 1: XSAVE

DRC supports the XSAVE condact, which will be replaced by SAVE condact automatically when the target platform does natively support saving to disk.

`XSAVE`

### Function 2: LOAD

DRC supports the XLOAD condact, which will be replaced by LOAD condact automatically when the target platform does natively support loading from disk.

`XLOAD`

### Functión 3: XMESSAGE

DRC supports the XMESSAGE and XMES condacts, which will be replaced my MESSAGE and MES if the target platform does not support loading messages from files.

```
XMESSAGE "Hello world!"
XMES "This is a message without carriage return"
```
