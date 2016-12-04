## FAQ: ¿debo separar la partición /home?

Esta es una recomendación típica para sistemas Linux complejos. Normalmente no necesitaremos separar particiones para los archivos de usuario, podemos dejar que la totalidad del sistema raiz de archivos **` / `** del nuevo Linux se instale en una única partición.

## FAQ: No quiero instalar la partición de SWAP 

La partición de disco Linux Swap es un recurso para en caso de que se agote la memoria RAM de ejecución de programas, se recurre al disco duro. Esto ocasina que los procesos puedan dar "tirones". Pero nos permite tener muchos programas en memoria.

Sobre swap podemos comentar:

- FIRtro no debe contar con el recurso de swap, Brutefir recomienda desactivar swap. Ver el capítulo de instalación para ver cómo desactivarlo.

- Es casi imposible que FIRtro consuma la RAM disponible en los ordenadores de hoy en día, incluso una RPI de 512M tiene margen, y la de 1G va sobradísima.

- La existencia de una partición swap no interfiere, pero si por ejemplo tenemos un disco SSD muy rápido pero con pocos "Gigas" disponibles, nos interesa optar por no dedicar ninguna partición para Linux Swap.

El programa de instalación de Linux que acompaña a Ubuntu, Lubuntu y otros derivados, da varias opciones:

1) instalar junto a Windows y activar un arranque Dual seleccionable por el usuario

2) hacer una instalación eliminando Windows, etc.... 

3) otras opciones

Con la primera opción y dejando hacer al instalador de Linux, será instalada una partición swap. 

Si elegimos la tercera opción "otras opciones", es donde podemos especificar si queremos dedicar o no una partición para swap y en caso afirmativo cuánto espacio le queremos dar.





