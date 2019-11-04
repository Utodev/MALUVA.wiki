You can create different packages for ZX Spectrum, depending on target: 

* [Spectrum +3 ](#plus3)
* [Spectrum DivMMC/DivIDE ESXDOS](#esxdos)
* [Spectrum Next](#next)

<a name="plus3"></a>
## Spectrum +3

For Spectrum +3 you should create a Spectrum .DSK file with the following:

* An interpreter, either English (DS48IE.P3F) or Spanish (DS48IS.P3F) one.
* A DDB file
* A SDG file with vectorial graphics (if any) and character set.
* A Spectrum .SCR file to use as loading screen.
* A BASIC loader.

The BASIC loader should be something like this:

```
10 CLEAR 24575: LOAD "DAAD.SCR" $SCREENS: LOAD "CHARSET.SDG" CODE XXXXX
20 LOAD "DS47IE.P3F" CODE 24576: LOAD "DAAD.DDB" CODE 33792: RANDOMIZE USR 24576
```

That will load screen named DAAD.SCR, then CHARSET.SDG file, then English interpreter DS47IE.P3F, and finally DAAD.DDB database before execution. If you don't need a loading screen just don't add the SCR file to disk and remove the LOAD $SCREENS part.

It's highly recomende you save that loader with name "DISK" and autorun, so it's loaded automatically from the LOADER option in the +3 menu.

```
SAVE "DISK" LINE 10
```


<a name="esxdos"></a>
## Spectrum with DivIDE/MMC and ESXDOS

<a name="next"></a>
## Spectrum Next

