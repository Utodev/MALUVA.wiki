For MSX with floppy disk support  you'll have to create a system .DSK file with MSXDOS 1 (with system files MSXDOS.SYS and COMMAND.COM). It's also compatible with MSXDOS 2.

Apart of that you should include:


* MSXDAAD.COM, avaliable at the Release folder of MALUVA
* DMSXI.Z80, the interpreter file, which you can find in DAAD package. Rename it to DAAD.Z80 before placing in into the disk.
* The MDG graphic file created with DAAD's DG and converted to MSX's MDG file. It should be a single graphic file (just one room) with the fort. Name it DAAD.MDG
* The DDB file generated with DAAD compiler, named DAAD.DDB

* Optionally you can add a file named DAAD.SC2 to the disk , which will be used as loading screen in that case.

With all that in the disk you can boot you MSX or emulator and run the game typing MSXDAAD. Of course you can rename MSXDAAD.COM to MYGAME.COM or whatever you prefer. Obviously, you should also add any .MS2 graphic images generated from .SC2 files.

Optionally,  you can rename the Z80, MDG and DDB files. To do that, you'll have to create a text file named FILES.BIN with just one row with 44 characters: first 11 for the MDG file name, next 11 characters for the DDB, 11 more for the  Z80 file and finally 11 more for the SC2 file. If the file name without extension is less than 8 characters, you'll have to fill with spaces. For instance if FILES.BIN contains "COCOLISOMDGCOCOLISODDBCOCOLISOZ80COCOLISOSCE"  (wihtout the quotes) files COCOLISO.MDG, COCOLISO.DDB and COCOLISO.Z80 would be loaded, and COCOLISO.SC2 if exists, while if FILES.BIN contains "TEST    GRATEXT    DDBDAADINT RUNCOCO    SCE" then TEST.GRA, TEXT.DDB and DAADINT.RUN would be loaded, and COCO.SCE if exists.



## Function 0 : Load raster image

This function loads an uncompressed raster image with a variable height on screen. 

Parameters: as first parameter, the number of image to load. For instance "EXTERN 12 0" load 012.MS2, and "EXTERN [Player] 0" loads image whose name is the number of the curren player location. This last call is very handy to replace "PICTURE [Player]" in your source code, so instead of vectorial graphics, raster images are loaded.

There is no problem in creating a picture with a number whose location does not exist in your game, for instance 137.MS2 in a game with just 12 locations. You can just show those pictures at will later in the game (EXTERN 137 0).


## Function 1: Save game

The first paremeter on this call is irrelvant, just put anything there ("0" would do it). You call this function by adding  "EXTERN 0 1" to your SCE file, and best way to do it is replacing SAVE condact. If when saving game an error occurs, system message #57 would be shown.

## Function 2: Load game

Opposite to previous one, is called with "EXTERN 0 2" and best way to use it is replacing LOAD condact in your game SCE file. Any error while loading will also show system message #57.


