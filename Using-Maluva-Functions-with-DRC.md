## Función 0 : XPICTURE

DRC soporta el condacto directamente:

`XPICTURE <picno>`

You can of course use indirection in that parameter, for instance use this call to load the picture whose number is the current location number:

`XPICTURE @38`

You can also use it directly to load a specific picture:

`XPICTURE 112`

The picture files should be available in the disk where the game is saved, and their file name should be in the following format:

`nnn.ext`

Where nnn is the picture number with three digits (i.e. 001, 067 or 212) and ext depends on target:

* ZXS: for ZX Spectrum +3 or ESXDOS (001.ZXS, 067.ZXS, 212.ZXS)
* NXT: for ZX Spectrum Next (001.NXT, 067.NXT, 212.NXT)
* MSX: for MSX (001.MSX, 067.MSX, 212.MSX)
* CPC: for CPC (001.CPC, 067.CPC, 212.CPC)
* 64: for Commodore 64. Important note: Commodore 64 files should not have the dot to separate number and extension (00164, 06764 and 212).


-------------

Esta función carga un gráfico raster sin comprimir de una altura variable en la pantalla. Los gráficos raster son generados por la herramienta SC2DAAD que está incluida en MALUVA. Para que se carguen por parte del EXTERN tiene que tener la extensión NXT y tener tres cifras para el número. Por ejemplo la localidad 12 debería tener un gráfico llamado 012.NXT

Parámetros: se pasará como segundo parámetro el número de gráfico a cargar, por ejemplo "EXTERN 12 0" cargará el gráfico 012.NXT, y "EXTERN [38] 0" cargará el gráfico de la localidad donde está el jugador (porque el flag 38 contiene el número de dicha localidad). Esta última llamada es especialmente útil para reemplazar en el fichero SCE la llamada "PICTURE [Player]" y así hacer que los gráficos vectoriales no salgan y en su lugar salgan los raster.

Notese que no hay problema en crear un gráfico con el número de una localidad que no existe, por ejemplo 137.NXTen una aventura con solo 12 localidades. Esos gráficos pueden usarse para ser mostrados a voluntad cuando se quiera (EXTERN 137 0).


## Función 1: Grabar partida 

Esta función tiene un parámetro adicional irrelevante (poner cualquier cosa), y permite grabar la partida en disco. Se llamaría con "EXTERN 0 1" y lo ideal es sustituir en nuestro fichero SCE el condacto SAVE por la misma. Si por cualquier razón no puede escribir el fichero (por ejemplo que el disco esté lleno o que se haya retirado el mismo) mostrará el mensaje del sistema 57 (error de E/S).

## Función 2: Cargar partida

Esta función tiene un parámetro adicional irrelevante (poner cualquier cosa), y permite cargar la partida desde disco. Se llamaría con "EXTERN 0 2" y lo ideal es sustituir en nuestro fichero SCE el condacto LOAD por la misma. Si por cualquier razón no puede leer el fichero (por ejemplo que no exista o que se haya retirado el disco) mostrará el mensaje del sistema 57 (error de E/S).

