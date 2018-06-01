For MSX with floppy disk support  you'll have to create a system .DSK file with MSXDOS 1 (with system files MSXDOS.SYS and COMMAND.COM). It's also compatible with MSXDOS 2.

Apart of that you should include:


* MSXDAAD.COM, avaliable at the Release folder of MALUVA
* DMSXI.Z80, the interpreter file, which you can find in DAAD package. Rename it to DAAD.Z80 before placing in into the disk.
* The MDG graphic file created with DAAD's DG and converted to MSX's MDG file. It should be a single graphic file (just one room) with the fort. Name it DAAD.MDG
* The DDB file generated with DAAD compiler, named DAAD.DDB

With all that in the disk you can boot you MSX or emulator and run the game typing MSXDAAD. Of course you can rename MSXDAAD.COM to MYGAME.COM or whatever you prefer. Obviously, you should also add any .MS2 graphic images generated from .SC2 files.

Optionally,  you can rename the Z80, MDG and DDB files. To do that, you'll have to create a text file named FILES.BIN with just one row with 33 characters: first 11 for the MDG file name, next 11 characters for the DDB, and finally 11 more for the  Z80 file. If the file name without extension is less than 8 characters, you'll have to fill with spaces. For instance if FILES.BIN contains "COCOLISOMDGCOCOLISODDBCOCOLISOZ80"  (wihtout the quotes) files COCOLISO.MDG, COCOLISO.DDB and COCOLISO.Z80 would be loaded, while if FILES.BIN caontains "TEST    GRATEXT    DDBDAADINT RUN" then TEST.GRA, TEXT.DDB and DAADINT.RUN would be loaded.


## Función 0 : Cargar Gráfico Raster

Esta función carga un gráfico raster sin comprimir de una altura variable en la pantalla. Los gráficos raster son generados por la herramienta SC2DAAD que está incluida en MALUVA. Para que se carguen por parte del EXTERN tiene que tener la extensión MS2 (por MSX mode 2) y tener tres cifras para el número. Por ejemplo la localidad 12 debería tener un gráfico llamado 012.MS2

Parámetros: se pasará como segundo parámetro el número de gráfico a cargar, por ejemplo "EXTERN 12 0" cargará el gráfico 012.MS2, y "EXTERN [Player] 0" cargará el gráfico de la localidad donde está el jugador. Esta última llamada es especialmente útil para reemplazar en el fichero SCE la llamada "PICTURE [Player]" (y el acompañante DISPLAY)  y así hacer que los gráficos vectoriales no salgan y en su lugar salgan los raster.

Notese que no hay problema en crear un gráfico con el número de una localidad que no existe, por ejemplo 137.MS2 en una aventura con solo 12 localidades. Esos gráficos pueden usarse para ser mostrados a voluntad cuando se quiera (EXTERN 0 137).


## Función 1: Grabar partida 

Esta función tiene un parámetro adicional irrelevante (poner cualquier cosa), y permite grabar la partida en disco. Se llamaría con "EXTERN 0 1" y lo ideal es sustituir en nuestro fichero SCE el condacto SAVE por la misma. Si por cualquier razón no puede escribir el fichero (por ejemplo que el disco esté lleno o que se haya retirado el mismo) mostrará el mensaje del sistema 57 (error de E/S).

## Función 2: Cargar partida

Esta función tiene un parámetro adicional irrelevante (poner cualquier cosa), y permite cargar la partida desde disco. Se llamaría con "EXTERN 0 2" y lo ideal es sustituir en nuestro fichero SCE el condacto LOAD por la misma. Si por cualquier razón no puede leer el fichero (por ejemplo que no exista o que se haya retirado el disco) mostrará el mensaje del sistema 57 (error de E/S).

