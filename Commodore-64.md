Para C64, debéis generar un fichero .DDB y colocar ese DDB en el disco, con la cabecera C64 adecuada (básicamente es meterle dos bytes al fichero al principio con los valores 0x80 y 0x38, en ese orden.


## Función 0 : Cargar Gráfico Raster

Esta función carga un gráfico raster sin comprimir de una altura variable en la pantalla. Los gráficos raster son generados por la herramienta SC2DAAD que está incluida en MALUVA. Para que se carguen por parte del EXTERN tiene que tener la extensión .64 y tener tres cifras para el número. Por ejemplo la localidad 12 debería tener un gráfico llamado 012.64. Bueno, en realidad esto no es del todo cierto, a la hora de meter el fichero en disco deberéis quitarle el punto, por lo que al final sería "01264".

Parámetros: se pasará como segundo parámetro el número de gráfico a cargar, por ejemplo "EXTERN 12 0" cargará el gráfico 01264, y "EXTERN [38] 0" cargará el gráfico de la localidad donde está el jugador (porque el flag 38 contiene el número de dicha localidad). Esta última llamada es especialmente útil para reemplazar en el fichero SCE la llamada "PICTURE [Player]" y así hacer que los gráficos vectoriales no salgan y en su lugar salgan los raster.

No hay problema en crear un gráfico con el número de una localidad que no existe, por ejemplo "13764" en una aventura con solo 12 localidades. Esos gráficos pueden usarse para ser mostrados a voluntad cuando se quiera (EXTERN 137 0).
