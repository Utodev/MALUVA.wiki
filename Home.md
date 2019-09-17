![English](http://www.ngpaws.com/wikires/english.gif) [Click here for english documentation](Start).


Maluva soporta distintas funciones, que dependen de la plataforma de destino. Por el momento está disponible para ZX Spectrum (ESXDOS y +3DOS), Amstrad CPC (disquete y interfaz M4), Commodore 64 (disco o SC2IEC, MSX disquete (MSXDOS 1.0) y ZX Spectrum Next (usando layer2 y la capa de compatibilidad ESXDOS).

Además, hay una versión bastante funcional para Dandanator, pero como es algo más complicado de manejar, si queréis usarla, contactad conmigo.

No todas las plataformas tienen las mismas funciones. Por ejemplo la versión para ESXDOS de MALUVA añade las funciones da cargar y grabar partida porque de otro modo se grabaría en cinta, pero la versión de CPC no las necesita porque DAAD ya es capaz de grabar en disco en CPC.

## INCLUSION EN EL CÓDIGO FUENTE

Para incluir MALUVA en el código fuente de DAAD debe hacerse incluyendo la directiva #extern junto con el nombre del fichero BIN de la distribución de Maluva que corresponda a la plataforma a generar, en la sección /CTL del SCE por ejemplo para así sería para ESXDOS:

/CTL    ;Sección de control
#extern MLV_ESX.BIN

Y asi sería para CPC:

/CTL    ;Sección de control
#extern MLV_CPC.BIN

Es importante, absolutamente necesario, que se coloque como lo primero que haya en esa sección, sin nada por delante, y obviamente es necesario copiar el fichero BIN correspondiente en la carpeta donde esté nuestro .SCE.

## FUNCIONES POR PLATAFORMA

Las llamadas a MALUVA se hacen mediante el condacto EXTERN, que tiene dos parámetros. Usaremos el segundo para indicar la función y el primero si es necesario para indicarle a la función en concreto un parámetro adicional.

Así una llamade EXTERN sería así:

EXTERN <parámetro adicional> <número de función> 

Si una función no necesitara parámetro adicional hay que ponerlo de todos modos (se puede poner un 0 mismamente). 

Algunos autores que sepan programar se preguntarán por qué esto va así y no al reves (primero la función y luego el parámetro), la respuesta es que DAAD permite indirección solo en el primer parámetro, y como se verá más adelante para algunos usos disponer de indirección es esencial.

* [[ZX Spectrum ESXDOS]]
* [[ZX Spectrum +3DOS]]
* [[Amstrad CPC]]
* [[MSX MSXDOS]]
* [[Commodore 64]]
* [[ZX Spectrum Dandanator]]
* [[ZX Spectrum Next]]

## SC2DAAD


SC2DAAD es un conversor pensado para convertir de distintos tipos de gráfico de ordenadores de 8 bit, a un formato propio para cada plataforma, que está pensado para ser cargado fácil desde cada una. 

SC2DAAD ahora mismo convierte:
- Para Spectrum de .SCR a .ZXS
- Para CPC de .SCR/.PAL (de CPCImgConv)  a .CPC
- Para C64 de HighResolution .ART (de Art Studio) a .64
- para MSX, de .SC2 a .MS2.
- para Spectrum Next, de PCX 256x192, 256 colore a .NXT

Podéis ejecutarlo sin parámetros para ver las opciones, o ejecutarlo con el parámetro zx/msx/cpc/c64/next para ver las opciones específicas de cada máquina.

Para compilar SC2DAAD solo necesitáis instalar freepascal (fp, y fpc-src) o Lazarus, y ejecutar "fpc SC2DAAD.PAS".
