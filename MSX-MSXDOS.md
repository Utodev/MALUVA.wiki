Para MSX en soporte de disquete, debéis crear un fichero DSK de sistema MSXDOS 1 (con los archivos  de sistema MSXDOS.SYS y COMMAND.COM). También es compatible con MSXDOS 2.

Además de lo estándar en un disco de sistema, debe incluirse:

* el fichero MSXDAAD.COM que podéis encontrar en la carpeta Release de MALUVA
* el fichero del intérprete DMSXI.Z80 que podéis encontrar en el paquete de DAAD, renombrado a DAAD.Z80
* el fichero de gráficos generado con DG de DAAD, y convertido a .MDG con la utilidad correspondiente. Debería ser un archivo con un solo gráfico y el font de caracteres que queráis. Deberá tener por nombre DAAD.MDG
* el fichero DDB generado con el compilador de DAAD, nombrado como DAAD.DDB
* opcionalmente, se puede añadir un fichero DAAD.SC2 que será cargado como pantalla de presentación.

Con todo eso en el disco podéis arrancar el MSX y teclear MSXDAAD para ejecutar el juego. Por supuesto podéis renombrar MSXDAAD.COM como queráis para que se llame MIJUEGO.COM o lo que prefiráis. Obviamente, si queréis añadir gráficos, deberéis añadir los ficheros .MS2 (ver más adelante) al mismo.

Opcionalmente, también podéis renombrar el fichero Z80, MDG, DDB y SC2. Para ello tenéis que crear un fichero de texto llamado FILES.BIN que contenga una fila con 44 caracteres: los 11 primero serían el nombre del fichero MDG, los 11 siguientes los del fichero DDB, los 11 siguientes del fichero Z80 y los 11 ultimos el SCE opcional. Si el nombre de fichero sin la extensión tiene menos de 8 caracteres hay que rellenar con espacios. Por ejemplo con un FILES.BIN que contenga "COCOLISOMDGCOCOLISODDBCOCOLISOZ80COCOLISOSC2"  (sin las comillas) se cargarían los ficheros COCOLISO.MDG, COCOLISO.DDB y COCOLISO.Z80 (y el COCOLISO.SC2 si existe), mientras que un FILES.BIN con contenido "TEST    GRATEXT    DDBDAADINT RUNCOCO    SC2" cargaría respectivamente los ficheros TEST.GRA, TEXT.DDB y DAADINT.RUN (y COCO.SC2 si existe).


## Función 0 : Cargar Gráfico Raster

Esta función carga un gráfico raster sin comprimir de una altura variable en la pantalla. Los gráficos raster son generados por la herramienta SC2DAAD que está incluida en MALUVA. Para que se carguen por parte del EXTERN tiene que tener la extensión MS2 (por MSX mode 2) y tener tres cifras para el número. Por ejemplo la localidad 12 debería tener un gráfico llamado 012.MS2

Parámetros: se pasará como segundo parámetro el número de gráfico a cargar, por ejemplo "EXTERN 12 0" cargará el gráfico 012.MS2, y "EXTERN [38] 0" cargará el gráfico de la localidad donde está el jugador (porque el flag 38 contiene dicha localidad). Esta última llamada es especialmente útil para reemplazar en el fichero SCE la llamada "PICTURE [Player]" (y el acompañante DISPLAY)  y así hacer que los gráficos vectoriales no salgan y en su lugar salgan los raster.

Notese que no hay problema en crear un gráfico con el número de una localidad que no existe, por ejemplo 137.MS2 en una aventura con solo 12 localidades. Esos gráficos pueden usarse para ser mostrados a voluntad cuando se quiera (EXTERN 137 0).


## Función 1: Grabar partida 

Esta función tiene un parámetro adicional irrelevante (poner cualquier cosa), y permite grabar la partida en disco. Se llamaría con "EXTERN 0 1" y lo ideal es sustituir en nuestro fichero SCE el condacto SAVE por la misma. Si por cualquier razón no puede escribir el fichero (por ejemplo que el disco esté lleno o que se haya retirado el mismo) mostrará el mensaje del sistema 57 (error de E/S).

## Función 2: Cargar partida

Esta función tiene un parámetro adicional irrelevante (poner cualquier cosa), y permite cargar la partida desde disco. Se llamaría con "EXTERN 0 2" y lo ideal es sustituir en nuestro fichero SCE el condacto LOAD por la misma. Si por cualquier razón no puede leer el fichero (por ejemplo que no exista o que se haya retirado el disco) mostrará el mensaje del sistema 57 (error de E/S).

