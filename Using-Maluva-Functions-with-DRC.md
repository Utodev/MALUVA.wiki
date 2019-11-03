## Function 0 : XPICTURE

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

## Function 1: XSAVE

DRC supports the XSAVE condact, which will be replaced by SAVE condact automatically when the target platform does natively support saving to disk.

`XSAVE`

## Function 2: LOAD

DRC supports the XLOAD condact, which will be replaced by LOAD condact automatically when the target platform does natively support loading from disk.

`XLOAD`

## Functión 3: XMESSAGE

DRC supports the XMESSAGE and XMES condacts, which will be replaced my MESSAGE and MES if the target platform does not support loading messages from files.

```
XMESSAGE "Hello world!"
XMES "This is a message without carriage return"
```