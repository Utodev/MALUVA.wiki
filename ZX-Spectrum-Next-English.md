For ESXDOS, you should create a TAP file just as if you were to create a cassette game. Then just place that .tap file in the same folder with the .NXT graphics, and run tape using NextOS features.

## Function 0 : Load raster image

This function loads an uncompressed raster image with a variable height on screen. 

Parameters: as first parameter, the number of image to load. For instance "EXTERN 12 0" load 012.NXT, and "EXTERN [Player] 0" loads image whose name is the number of the curren player location. This last call is very handy to replace "PICTURE [Player]" in your source code, so instead of vectorial graphics, raster images are loaded.

There is no problem in creating a picture with a number whose location does not exist in your game, for instance 137.NXTin a game with just 12 locations. You can just show those pictures at will later in the game (EXTERN 137 0).


## Function 1: Save game

The first paremeter on this call is irrelvant, just put anything there ("0" would do it). You call this function by adding  "EXTERN 0 1" to your SCE file, and best way to do it is replacing SAVE condact. If when saving game an error occurs, system message #57 would be shown.

## Function 2: Load game

Opposite to previous one, is called with "EXTERN 0 2" and best way to use it is replacing LOAD condact in your game SCE file. Any error while loading will also show system message #57.

