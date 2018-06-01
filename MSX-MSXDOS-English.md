For MSX with floppy disk support  you'll have to create a system .DSK file with MSXDOS 1 (with system files MSXDOS.SYS and COMMAND.COM). It's also compatible with MSXDOS 2.

Apart of that you should include:


* MSXDAAD.COM, avaliable at the Release folder of MALUVA
* DMSXI.Z80, the interpreter file, which you can find in DAAD package. Rename it to DAAD.Z80 before placing in into the disk.
* The MDG graphic file created with DAAD's DG and converted to MSX's MDG file. It should be a single graphic file (just one room) with the fort. Name it DAAD.MDG
* The DDB file generated with DAAD compiler, named DAAD.DDB

With all that in the disk you can boot you MSX or emulator and run the game typing MSXDAAD. Of course you can rename MSXDAAD.COM to MYGAME.COM or whatever you prefer. Obviously, you should also add any .MS2 graphic images generated from .SC2 files.

Optionally,  you can rename the Z80, MDG and DDB files. To do that, you'll have to create a text file named FILES.BIN with just one row with 33 characters: first 11 for the MDG file name, next 11 characters for the DDB, and finally 11 more for the  Z80 file. If the file name without extension is less than 8 characters, you'll have to fill with spaces. For instance if FILES.BIN contains "COCOLISOMDGCOCOLISODDBCOCOLISOZ80"  (wihtout the quotes) files COCOLISO.MDG, COCOLISO.DDB and COCOLISO.Z80 would be loaded, while if FILES.BIN caontains "TEST    GRATEXT    DDBDAADINT RUN" then TEST.GRA, TEXT.DDB and DAADINT.RUN would be loaded.

