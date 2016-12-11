# Brutefir: Conceptos

Para un primer acercamiento a Brutefir, que es el núcleo de FIRtro, se recomienda la lectura de:

- **[Wiki: Brutefir - Conceptos](https://github.com/AudioHumLab/FIRtro/wiki/806-Brutefir:-Conceptos)**
- La [página oficial de Brutefir](https://www.ludd.ltu.se/~torger/brutefir.html) como referencia.

# Configurar Brutefir: brutefir_config

El archivo **`~/lspk/miAltavoz/Fs/brutefir_config`** define:

- Los ajustes de procesamiento: Fs, profundidad de bits (32/64), longitud y particionado de los filtros, umbral de dB para powersave, avisos (run-time warnings).
- Los ajustes de I/O: mapeo de entradas y salidas, delays, dither.
- La colección coeffs que se podrán aplicar para filtrado.
- La estructura de filtrado (filters) con los correspondientes coeff de arranque.
- La atenuación y polaridad aplicada a cada salida (vía).

Podemos tomar como modelo uno de los ejemplos proporcionados en el paquete de instalación para confeccionar el archivo `brutefir_config` adecuado para nuestro altavoz.

## Generación automática de `brutefir_config`

Para comodidad, disponemos del script **`brutefir_config.py`** que permite [generar de forma automática](https://github.com/AudioHumLab/FIRtro/wiki/803-El-script-brutefir_config.py) el archivo, en función de los archivos encontrados en la carpeta del altavoz. Ver los detalles en [anexo](https://github.com/AudioHumLab/FIRtro/wiki/803-El-script-brutefir_config.py).

(i) Los `coeff` cargados al arranque en las etapas `filter` pueden ser cambiados al vuelo.

**(i) NOTA**: es recomendable mapear las vías de graves en los puertos `system:playback_1 y 2` de Jack. Si experimentamos con aplicaciones de audio en jack, a veces vienen diseñadas para autoconectarse a los primeros puertos system:playback_X disponibles en Jack, lo cual puede ser peligroso si ahí hay conectado un tweeter.
