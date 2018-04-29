# MODO DE USO


Maluva soporta distintas funciones, que dependen de la plataforma de destino. El objetivo es tener disponible MALUVA para ZX Spectrum (disco +3), ZX Spectrum (ESXDOS), Amstrad CPC (disquete y M4), Amstrad CPC (M4) y MSX (cartucho). Por el momento solo está disponible para ZX Spectrum (ESXDOS) y Amstrad CPC (ambas en estado de beta), por lo que algunas cosas podrían cambiar.

## INCLUSION EN EL CÓDIGO FUENTE

Para incluir MALUVA en el código fuente de DAAD debe hacerse incluyendo la directiva #extern junto con el nombre del fichero BIN de la distribución de Maluva que corresponda a la plataforma a generar, en la sección /CTL del SCE por ejemplo para así sería para ESXDOS:

/CTL    ;Sección de control
#extern MLV_ESX.BIN

Y asi sería para CPC:

/CTL    ;Sección de control
#extern MLV_CPC.BIN

Es importante, absolutamente necesario, que se coloque como lo primero que haya en esa sección, sin nada por delante, y obviamente es necesario copiar el fichero BIN correspondiente en la carpeta donde esté nuestro .SCE.

## FUNCIONES POR PLATAFORMA

* [[ZX Spectrum ESXDOS]]

Las llamadas a MALUVA se hacen mediante el condacto EXTERN, que tiene dos parámetros. Usaremos el segundo para indicar la función y el primero si es necesario para indicarle a la función en concreto un parámetro adicional.

Así una llamade EXTERN sería así:

EXTERN <parámetro adicional> <número de función> 

Si una función no necesitara parámetro adicional hay que ponerlo de todos modos (se puede poner un 0 mismamente). 

Algunos autores que sepan programar se preguntarán por qué esto va así y no al reves (primero la función y luego el parámetro), la respuesta es que DAAD permite indirección solo en el primer parámetro, y como se verá más adelante para algunos usos disponer de indirección es esencial.


# CPC 3" y CPC M4


Para CPC, debéis generar un fichero BIN como de costumbre. Después basta con colocar ese .BIN en la misma carpeta que los gráficos (en el caso de M4). Las herramientas MALUVA incluyen un sustituto de la herramienta MCRF para CP/M necesaria para esto, por si queréis utilizarla por comodidad.

= Función 0 : Cargar Gráfico Raster =

Esta función carga un gráfico raster sin comprimir de una altura variable en la pantalla. Los gráficos raster son generados por la herramienta SC2DAAD que está incluida en MALUVA, deben tener la extensión "CPC", y el número debe tener 3 cifras. Por ejemplo el gráfico de la localidad 12 sería 012.CPC.

Parámetros: se pasará como segundo parámetro el número de gráfico a cargar, por ejemplo "EXTERN 12 0" cargará el gráfico 012.CPC, y "EXTERN [Player] 0" cargará el gráfico de la localidad donde está el jugador. Esta última llamada es especialmente útil para reemplazar en el fichero SCE la llamada "PICTURE [Player]" y así hacer que los gráficos vectoriales no salgan y en su lugar salgan los raster.

Notese que no hay problema en crear un gráfico con el número de una localidad que no existe, por ejemplo 137.CPC en una aventura con solo 12 localidades. Esos gráficos pueden usarse para ser mostrados a voluntad cuando se quiera (EXTERN 0 137).

# MSX


[Pendiente]


# +3DOS


[Pendiente]


SC2DAAD
=======

SC2DAAD es un conversor pensado para convertir de distintos tipos de gráfico de ordenadores de 8 bit, a un formato propio para cada plataforma, que está pensado para ser cargado fácil desde cada una. 

SC2DAAD ahora mismo solo convierte de .SCR de Spectrum a .ZXS para Spectrum, y de SCR/PAL (de CPCImgConv)  en CPC, a .CPC para Amstrad, pero la intención es convertir .SC2 de MSX en el futuro.

En la distribución en Github está el ejecutable para Windows, pero para compilar SC2DAAD solo necesitáis instalar freepascal (fpc) o Lazarus, y ejecutar "fpc SC2DAAD.PAS".
