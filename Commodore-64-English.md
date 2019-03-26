
The extension for Commodore 64 works both 1541 floppy disk,and SD2IEC interface.

For C64 you should generate the usual disk and put the image files in the same folder the game is. 

## Function 0 : Load raster image

This function loads an image file with variable height. Files should have three digits for the number and "64" as ending. For instance image for location 12 should be "01264".

Parameters: as first parameter, the number of image to load. For instance "EXTERN 12 0" load 012.ZXS, and "EXTERN [Player] 0" loads image whose name is the number of the curren player location. This last call is very handy to replace "PICTURE [Player]" in your source code, so instead of vectorial graphics, raster images are loaded.

There is no problem in creating a picture with a number whose location does not exist in your game, for instance "13764" in a game with just 12 locations. You can just show those pictures at will later in the game (EXTERN 0 137).

