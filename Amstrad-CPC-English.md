
The extension for Amstrad CPC works both on AMSDOS with 3" floppy disk,and M4 interface.

For CPC you should generate the usual BIN file and then put the .CPC image files in the same folder/disk. MALUVA tools include a replacement for MCRF CP/M tool, so you can use it from Windows/OSX/Linux easily.la por comodidad.

## Function 0 : Load raster image

This function loads an uncompressed image file with variable height. Files should have three digits for the number and .CPC extension. For instance image for location 12 should be 012.CPC.

place that .tap file in the same folder with the .ZXS graphics, and run from ESXDOS NMI menu.

Function 0 : Load raster image
This function loads an uncompressed raster image with a variable height on screen.

Parameters: as first parameter, the number of image to load. For instance "EXTERN 12 0" load 012.ZXS, and "EXTERN [Player] 0" loads image whose name is the number of the curren player location. This last call is very handy to replace "PICTURE [Player]" in your source code, so instead of vectorial graphics, raster images are loaded.

There is no problem in creating a picture with a number whose location does not exist in your game, for instance 137.ZXS in a game with just 12 locations. You can just show those pictures at will later in the game (EXTERN 0 137).

