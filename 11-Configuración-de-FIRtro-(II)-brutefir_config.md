# Brutefir: Conceptos

Para un primer acercamiento a Brutefir, que es el núcleo de FIRtro, se recomienda la lectura de:

- **[Wiki: Brutefir - Conceptos](https://github.com/AudioHumLab/FIRtro/wiki/806-Brutefir:-Conceptos)**
- La [página oficial de Brutefir](https://www.ludd.ltu.se/~torger/brutefir.html) como referencia.

# Configurar Brutefir: `brutefir_config`

El archivo **`~/lspk/miAltavoz/Fs/brutefir_config`** define:

- Los ajustes de procesamiento: Fs, resolución interna de coma flotante (32/64 bits), longitud y particionado de los filtros, umbral de dB para powersave, avisos (run-time warnings).
- Los ajustes de I/O: mapeo de entradas y salidas, delays, dither.
- La colección **`coeffs `** que se podrán aplicar para filtrado.
- La estructura de filtrado (**`filters`**) con los correspondientes `coeff `de arranque.
- La atenuación y polaridad aplicada a cada salida (vía).

Podemos tomar como modelo uno de los ejemplos proporcionados en el paquete de instalación para confeccionar el archivo `brutefir_config` adecuado para nuestro altavoz.

## Cambio de filtros

Los `coeff` cargados al arranque en las etapas `filter` podrán ser cambiados al vuelo.

## Mapeo de vías

### (i) NOTA IMPORTANTE
Una buena práctica es **NO mapear** las **vías de agudos** (tweeters) en los puertos **`system:playback_1/2`** de Jack

Algunas aplicaciones de reproducción como MPD, y otras, vienen diseñadas por defecto para autoconectarse a los primeros puertos `system:playback_X` disponibles en Jack, lo cual puede ser peligroso si ahí hay conectado un tweeter. Mejor empezar el mapeo por las vías de graves :-)

# Generación automática de `brutefir_config`

Para comodidad, disponemos del script **`do_brutefir_config.py`** que permite generar de forma automática el archivo `brutefir_config` en la carpeta del altavoz.

El contenido resultante en `brutefir_config` será en función de:

- (1) Un archivo de usuario **`~/custom/brutefir.ini`** que especifica parámetros generales:

    - la longitud y particionado de filtros, si se usa dither, etc 
    - el mapeo de entradas y salidas (VIAS) en JACK, así como la polaridad, atenuación y delays de las salidas.
    (Ver [apartado](https://github.com/AudioHumLab/FIRtro/wiki/11-Configuraci%C3%B3n-de-FIRtro-(II)-brutefir_config#mapeo-de-v%C3%ADas-configurable-en-custombrutefirini) más abajo)

- (2) Y de **la relación de pcms de filtrado que se encuentren en la carpeta del altavoz**. Cada archivo `filtro.pcm` debe acompañarse de un archivo `filtro.ini` que contiene la ganancia del filtro, para ser tenida en cuenta a la hora de declarar los `coeff` en `brutefir_config`.

También se genera el archivo informativo `~/lspk/altavoz/Fs/filters.ini`, con la clasificación de filtros pcm encontrados y su ganancia.

En función de los nombres de archivos de filtro encontrados, se construirá una estructura de filtrado multivía adecuada, o full range en su caso.

## Nombrado de los `archivos.pcm` de filtros FIR

Los archivos.pcm deben nombrarse indicando el tipo de filtro, un guión y la vía de corte. Luego puede seguirse un guión bajo y un texto descriptivo, finalizando con `.pcm`:

    tt-vv_descriptivo.pcm. 

Por ejemplo

    lp-lo_mi2vias.pcm        paso bajo para ecualizar la via de graves, filtro de fase lineal (lp).
    lp-hi_mi2vias.pcm        paso alto para ecualizar la vía de agudos, fase lineal.
    lp-sw_miSub.pcm          paso bajo para ecualizar un subwoofer, fase lineal
    mp-fr_miCajaPasiva.pcm   paso banda para ecualizar una caja pasiva, fase mínima.

Gracias a esta sintaxis, se podrá construir el archivo `brutefir_config` con la cadena de filtros adecuada.

### Subwofers

En caso de encontrar filtros xx-**sw**_xxx.pcm para subwoofer se incluirá automáticamente una etapa de filtrado a partir de la mezcla ponderada de las señales L y R provenientes de la etapa de drc, la misma etapa que proporciona la señal a las etapas de filtrado de vías.

### Altavoces con filtros pasivos o full range

En caso de encontrar filtros xx-**fr**_xxx.pcm, la estructura de filtrado se adaptará a una única via.

### Ejemplo de pareja de archivos para definir un filtro.

Debido a que un archivo `.pcm` para filtrado solo contiene la secuencia de muestras PCM de una respuesta a impulso, podemos acompañarlo de un archivo `.ini` en el que podemos indicar la ganancia respecto a la unidad 0 dB. Ejemplo

**`lp-hi_2vias.pcm`**  # archivo raw con muestras PCM

**`lp-hi_2vias.ini`**  # archivo de texto con el siguiente contenido:

        [miscel]
        gain = -3.7

la ganacia -3.7 será trasladada automáticamente en la definición del correspondiente **`coeff `** en **`brutefir_config`**.

## Mapeo de vías configurable en ~/custom/brutefir.ini

En **[anexo](https://github.com/AudioHumLab/FIRtro/wiki/804-archivo-brutefir.ini)** se muestra un ejemplo completo de este archivo, veamos la sección `[outputs]` para mapear dos vías:

    [outputs]
    ; los nombres de las vías deben ser 'vv_c'
    ;   vv (via):       'lo' | 'mi' | 'hi' | 'fr' (full range)
    ;   c  (canal):     'l'  | 'r'  
    ; el nombre del (los) subwoofer sería sw_N (con N >= 1) 

    ; via  = jack-port                   levelAtten  polarity   delay(ms)
    lo_l   = system:playback_1               0.0       1          0
    lo_r   = system:playback_2               0.0       1          0
    hi_l   = system:playback_3              14.0      -1          0
    hi_r   = system:playback_4              14.0      -1          0
    sw_1   = system:playback_5              12.0      -1          7.3

IMPORTANTE: se recomienda que el mapeo de los graves se realice a system:playback_1/2, debido a que si accidentalmente ocurriera una conexión inesperada en jack, ésta suele ocurrir en los dos primeros puertos de la tarjeta del sistema.