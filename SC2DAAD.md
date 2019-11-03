## SC2DAAD

SC2DAAD is a command line converter from several 8 bit computer graphic formats to the format used by MALUVA for each platform, which also differs per platform. 

SC2DAAD converts right now:
- From Spectrum .SCR to .ZXS
- From CPC .SCR/.PAL (from CPCImgConv) to .CPC
- From C64 .ART (from Art Studio) to .64
- From MSX .SC2 to .MS2.
- From PCX 256x192, 256 colors, to .NXT

SC2DAAD generates files where you can specify the number of lines of pixels you keep from the original file. So for instance if you have a ZX Spectrum SCR file, which is 192 high, you can specify 96 and then the output ZXS file will contain only the first 96 lines of the SCR file.

You can execute SC2DAAD without parameters for help

```SC2DAAD```

or specify a target followed by HELP to get help for some specific target:

```
SC2DAAD ZX HELP
SC2DAAD NEXT HELP
SC2DAAD CPC HELP
```