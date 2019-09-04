
Maluva supports several functions depending on target platfom. It is avaliable for ZX Spectrum (ESXDOS), Amstrad CPC (real disk and M4 interface) and MSX disks (MSXDOS 1.0 or above).

Not every platform has same function. For instance ESXDOS version supports loading/saving to disk, but Amstrad CPC doesn't cause DAAD already supports saving/loading to/from floppy and/or M4. 

## INCLUDING MALUVA IN YOUR SOURCE CODE

To include MALUVA in DAAD source you have to add the #extern reserved word just after the /CTL heading. For instance, for ESXDOS you have to write:

```
/CTL    ;Sección de control
#extern MLV_ESX.BIN
```

And for CPC:

```
/CTL    ;Sección de control
#extern MLV_CPC.BIN
```

It's important, actually necessery, to put #extern order first in that section. No other code should be placed in between /CTL and #extern.

## FUNCTIONS PER PLATFORM

MALUVA calls are made via EXTERN condact, which has two parameters. We will use second one to set the function number and the first one to provide an additional parameter if the function requires it.

So an extern call would be like this:

```EXTERN <parameter> <function number> ```

If a given function does not require any parameter you have to put it anyway (just place a "0" there).
[texto](enlace)
* [ZX Spectrum ESXDOS](ZX Spectrum ESXDOS English)
* [ZX Spectrum Plus3](ZX Spectrum Plus 3 English)
* [Amstrad CPC](Amstrad CPC English)
* [MSX MSXDOS](MSX MSXDOS English)
* [Commodore 64](Commodore 64 English)
* [ZX Spectrum Dandanator](ZX Spectrum Dandanator English)

## SC2DAAD

SC2DAAD is a converter from several 8 bit computer graphic format to the format used by MALUVA, which also differs per platform. 

SC2DAAD converts right now:
- From Spectrum .SCR to .ZXS
- From CPC .SCR/.PAL (from CPCImgConv) to .CPC
- From C64 .ART (from Art Studio) to .64
- From MSX .SC2 to .MS2.

The online distribution includes only Windows binaries for SC2DAAD, but it's source is easy to compile, just downloads Free pascal (fpc) and fpc-src or whole Lazarus package and run

```fpc SC2DAAD.PAS```
