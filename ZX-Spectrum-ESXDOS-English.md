For ESXDOS, you should create a TAP file just as if you were to create a cassette game. Then just place that .tap file in the same folder with the .ZXS graphics, and run from ESXDOS NMI menu.


## Function 0 : Load raster image

This function loads an uncompressed raster image with a variable height on screen. 

Parameters: as first parameter, the number of image to load. For instance "EXTERN 12 0" load 012.ZXS, and "EXTERN [Player] 0" loads image whose name is the number of the curren player location. This last call is very handy to replace "PICTURE [Player]" in your source code, so instead of vectorial graphics, raster images are loaded.

There is no problem in creating a picture with a number whose location does not exist in your game, for instance 137.ZXS in a game with just 12 locations. You can just show those pictures at will later in the game (EXTERN 0 137).


## Función 1: Grabar partida 

Esta función tiene un parámetro adicional irrelevante (poner cualquier cosa), y permite grabar la partida en disco. Se llamaría con "EXTERN 0 1" y lo ideal es sustituir en nuestro fichero SCE el condacto SAVE por la misma. Si por cualquier razón no puede escribir el fichero (por ejemplo que el disco esté lleno o que se haya retirado el mismo) mostrará el mensaje del sistema 57 (error de E/S).

## Función 2: Cargar partida

Esta función tiene un parámetro adicional irrelevante (poner cualquier cosa), y permite cargar la partida desde disco. Se llamaría con "EXTERN 0 2" y lo ideal es sustituir en nuestro fichero SCE el condacto LOAD por la misma. Si por cualquier razón no puede leer el fichero (por ejemplo que no exista o que se haya retirado el disco) mostrará el mensaje del sistema 57 (error de E/S).

