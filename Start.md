
Maluva supports several functions depending on target platfom. Our commitment is making MALUVA portable to ZX Spectrum (+3DOS), ZX Spectrum(ESXDOS), Amstrad CPC (AMSDOS and M4) and MSX (cart).For the time being is only avaliable for ZX Spectrum (ESXDOS) and  Amstrad CPC.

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

* [[ZX Spectrum ESXDOS English]]
* [[Amstrad CPC English]]
* [[MSX MSXDOS English]]
* [[ZX Spectrum +3DOS English]]
* [[ZX Spectrum Dandanator English]]

## SC2DAAD


SC2DAAD is a converter from several 8 bit computer graphic format to the format used by MALUVA, which also differs per platform. 

SC2DAAD converts right now from Spectrum .SCR to .ZXS for DAAD, from .SCR/.PAL (from CPCImgConv) from CPC, to .CPC for DAAD, and for MSX .SC2 to .MS2.

The online distribution includes only Windows binaries for SC2DAAD, but it's source is easy to compile, just downloads Free pascal (fpc) or Lazarus and run

```fpc SC2DAAD.PAS```
