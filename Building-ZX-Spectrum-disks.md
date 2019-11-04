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
10 CLEAR 24575: LOAD "DAAD.SCR" $SCREENS
20 LOAD "DS47IE.P3F" CODE : LOAD "DAAD.DDB" CODE 33792: RANDOMIZE USR 24576
```



<a name="esxdos"></a>
## Spectrum with DivIDE/MMC and ESXDOS

<a name="next"></a>
## Spectrum Next

