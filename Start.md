
Maluva supports several functions depending on target platfom. It is avaliable for ZX Spectrum (ESXDOS and +3), Amstrad CPC (real disk and M4 interface), MSX disks (MSXDOS 1.0 or above), Commodore 64 and ZX Spectrum Next (layer 2 images, using ESXDOS compatibility).

Not every platform has same function. For instance ESXDOS version supports loading/saving to disk, but Amstrad CPC doesn't cause DAAD already supports saving/loading to/from floppy and/or M4. 

## MALUVA and DRC

Maluva can work with original DAAD compiler (DC) or new DAAD compiler (DRC). Some advantages of Maluva, as extra messages loaded from disk, are not supported by old DC though.

## INCLUDING MALUVA IN YOUR SOURCE CODE

To include MALUVA in DAAD source you have to add the #extern reserved word:


```
For DC just after the /CTL section:

/CTL    
#extern MLV_ESX.BIN
```

```
For DRC just before the /CTL section:

#extern "MLV_CPC.BIN"
/CTL    
```

Please notice DRC expects Maluva binary to be in between quotes. Also take in mind you will have to include the Maluva binary for your target. So for instance in the examples above the binary for ZX Spectrum-ESXDOS is being used in the first example, and CPC target is being used in second one.


## FUNCTIONS PER PLATFORM

MALUVA calls are made via EXTERN condact, which has two parameters. We will use second one to set the function number and the first one to provide an additional parameter if the function requires it.

So an extern call would be like this:

```EXTERN <parameter> <function number> ```

If a given function does not require any parameter you have to put it anyway (just place a "0" there).

Current available functions are:

* Function 0: displays a raster picture, parameter 1 is the picture number
* Function 1: saves game status, requires no additional parameters.
* Function 2: loads game status, requires no additional parameters.
* Function 3: displays a message saved in a separated file. Firs parameter is the least significant byte of an offset, and there is an additional thrid byte (a byte saved after the condact in the DDB file) which holds the most significant byte. That offset is understood by Maluva as the position within a file, or within several files that make a total of 64K maximum. Although it is possible to work with this files using DC, only the new compiler DRC handles that for you, by using the XMES and XMESSAGE condacts, which make all this transparent for you (you use XMES or XMESSAGE just as MES or MESSAGE and DRC will generate the EXTERN calls automatically).

So which functions are supported by each target?

* [[ZX Spectrum ESXDOS English]]
* [[ZX Spectrum Plus3 English]]
* [[Amstrad CPC English]]
* [[MSX MSXDOS English]]
* [[Commodore 64 English]]
* [[ZX Spectrum Next English]]
* [[ZX Spectrum Dandanator English]]

## SC2DAAD

SC2DAAD is a converter from several 8 bit computer graphic format to the format used by MALUVA, which also differs per platform. 

SC2DAAD converts right now:
- From Spectrum .SCR to .ZXS
- From CPC .SCR/.PAL (from CPCImgConv) to .CPC
- From C64 .ART (from Art Studio) to .64
- From MSX .SC2 to .MS2.
- From PCX 256x192, 256 colors, to .NXT


SC2DAAD is easy to compile, just downloads Free pascal (fpc) and fpc-src or whole Lazarus package and run

```fpc SC2DAAD.PAS```
