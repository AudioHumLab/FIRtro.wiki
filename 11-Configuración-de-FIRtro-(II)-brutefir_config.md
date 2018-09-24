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

```
    ~$ do_brutefir_config.py -h

    Construye un archivo 'brutefir_config' para FIRtro.

    Uso:
        do_brutefir_config.py lskp/ALTAVOZ  [FS] [-w | -h]

            FS          fs por defecto 44100
            -w          escribe la salida en lspk/ALTAVOZ/FS/brutefir_config
            -h --help   muestra esta ayuda

    El archivo 'brutefir_config' se construye en función de:

    1. Un archivo de configuración 'lspk/ALTAVOZ/brutefir_config.ini' preparado
       por el USUARIO que especifica los parámetros necesarios:

        - La longitud y particionado de filtros, si se usa dither, etc

        - El MAPEO de entradas y salidas en JACK, así como la polaridad,
          atenuación y delays de las salidas.

    2. La relación de pcms de filtrado que el USUARIO haya depositado
       en la carpeta de audio altavoz 'lspk/ALTAVOZ/FS'

    Cada .pcm puede acompañarse de un .ini indicando la ganancia del FIR,
    entonces se incorporará en la declaración 'coeff' correspondiente.

    Este script hace uso del módulo 'scanfilters.py' que genera el archivo auxiliar
    'lspk/ALTAVOZ/FS/filters.scan', con la clasificación de filtros pcm encontrados
    en la carpeta del altavoz.

    Se construirá una estructura de filtrado adecuada en función de los NOMBRES de
    los archivos .PCM encontrados.

    En caso de encontrar filtros 'sw' para subwoofer se incluirá una etapa de filtrado
    a partir de la mezcla ponderada de los canales L y R.

    Se priorizan los filtros 'lp' para construir la cadena de filtrado,
    si no existieran se usarán los 'mp'.
```

##    REGLAS DE NOMBRADO de archivos pcm:

```
    Todos los .pcm admiten opcionalmente una cadena '_descriptivo' antes del sufijo '.pcm'

    - pcms de DRC

        drc-N-C.pcm
        drc-N-C_descriptivo.pcm

        N: secuencial desde 1
        C: canal 'L' o  'R' al que va destinado

    - pcms de VIAS ordinarias (separadas en cada canal)

        aa-bb.pcm
        aa-bb-C.pcm                 Opcional para dedicar el pcm a un CANAL
        aa-bb_descriptivo.pcm
        aa-bb-C_descriptivo.pcm

        aa: 'lp' 'mp'
        bb: 'hi' 'mi' 'lo' 'fr'     (fr indica "full range")
        C:  'L' 'R'                 (opcional)

    - pcms de SUBWOOFER (recibirán la señal de todos los canales)

        aa-sw-ID.pcm
        aa-sw-ID_descriptivo.pcm

        aa: 'lp' 'mp'
        ID: identificador         (preferiblemente breve)
```

Gracias a esta sintaxis, se podrá construir el archivo `brutefir_config` con la cadena de filtros adecuada.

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