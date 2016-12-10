## Anexo: el script brutefir_config.py

El script de usuario `brutefir_config.py` permite generar un archivo **`brutefir_config`** en la carpeta del altavoz. El contenido de dicho archivo será en función de:

- (1) Un archivo de usuario `~/custom/brutefir.ini` que especifica parámetros generales, una configuración básica:
    - la longitud y particionado de filtros, si se usa dither, etc 
    - el mapeo de entradas y salidas en JACK, así como la polaridad, atenuación y delays de las salidas.

- (2) Y de la relación de pcms de filtrado que se encuentre dentro de la carpeta del altavoz. Cada archivo `filtro.pcm` debe acompañarse de un archivo `filtro.ini` que contiene la ganancia del filtro, para ser tenida en cuenta a la hora de declarar los `coeff` en `brutefir_config`.

El script hace uso del módulo `scanfilters.py` que genera el archivo auxiliar `~/lspk/altavoz/Fs/filters.ini`, con la clasificación de filtros pcm y su ganancia que se ha encontrado en la carpeta del altavoz. Véase un ejemplo más abajo.

Este archivo `filters.ini` permitirá generar automáticamente el archvo `~/lspk/altavoz/Fs/brutefir_config`.

En función de los nombres de archivos de filtro encontrados, se construirá una estructura de filtrado multivía adecuada, o full range en su caso.

En caso de encontrar filtros "sw" para subwoofer se incluirá automáticamente una etapa de filtrado a partir de la mezcla ponderada de las señales L y R provinientes de la etapa de drc, la misma etapa que proporciona la señal a las etapas de filtrado de vías.