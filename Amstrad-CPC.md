
El extern para Amstrad CPC funciona tanto con disquetes de 3" como con la expansión M4.

Para CPC, debéis generar un fichero BIN como de costumbre. Después basta con colocar ese .BIN en la misma carpeta que los gráficos (en el caso de M4). El [proyecto DRC](https://github.com/Utodev/DRC) incluye un sustituto de la herramienta MCRF para CP/M necesaria para esto, por si queréis utilizarla por comodidad.

## Función 0 : Cargar Gráfico Raster

Esta función carga un gráfico raster sin comprimir de una altura variable en la pantalla. Los gráficos raster son generados por la herramienta SC2DAAD que está incluida en MALUVA, deben tener la extensión "CPC", y el número debe tener 3 cifras. Por ejemplo el gráfico de la localidad 12 sería 012.CPC.

Parámetros: se pasará como segundo parámetro el número de gráfico a cargar, por ejemplo "EXTERN 12 0" cargará el gráfico 012.CPC, y "EXTERN [38] 0" cargará el gráfico de la localidad donde está el jugador (porque el flag 38 contiene dicha localidad). Esta última llamada es especialmente útil para reemplazar en el fichero SCE la llamada "PICTURE [Player]" y así hacer que los gráficos vectoriales no salgan y en su lugar salgan los raster.

Notese que no hay problema en crear un gráfico con el número de una localidad que no existe, por ejemplo 137.CPC en una aventura con solo 12 localidades. Esos gráficos pueden usarse para ser mostrados a voluntad cuando se quiera (EXTERN 137 0).

