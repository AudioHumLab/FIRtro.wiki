# Preparar los filtros en la carpeta del altavoz

Con el paquete de instalación se entregan tres ejemplos de configuraciones típicas:

    /home/firtro/lspk/ejemplo3vias/
    /home/firtro/lspk/ejemplo2vias/
    /home/firtro/lspk/ejemplo1via/

La carpeta del altavoz debe tener la siguiente estructura básica:

    /home/firtro/lspk/mialtavoz/
                           └── 44100/
                                   ├── drc-1/
                                   ├── drc-2/ (… etc son opcionales)

Un ejemplo:

    firtro@firtro:~$ tree lspk/mialtavoz/
    lspk/mialtavoz/
    ├── 44100
    │   ├── [brutefir_config]
    │   ├── drc-1
    │   │   ├── L escucha_3m.ini
    │   │   ├── L escucha_3m.pcm
    │   │   ├── R escucha_3m.ini
    │   │   └── R escucha_3m.pcm
    │   ├── drc-1-L.pcm (softlink --->  drc-1/L escucha_3m.pcm )
    │   ├── drc-1-R.pcm (softlink --->  drc-1/R escucha_3m.pcm )
    │   ├── drc-2
    │   │   ├── L escucha_2m.ini
    │   │   ├── L escucha_2m.pcm
    │   │   ├── R escucha_2m.ini
    │   │   └── R escucha_2m.pcm
    │   ├── drc-2-L.pcm (softlink --->  drc-2/L escucha_2m.pcm )
    │   ├── drc-2-R.pcm (softlink --->  drc-2/R escucha_2m.pcm )
    … 
    …
    │   ├── filters.ini
    │   ├── lp-hi.ini
    │   ├── lp-hi.pcm
    │   ├── lp-lo.ini
    │   └── lp-lo.pcm
    ├── rew
    │   ├── L_REW_9pos_avg.txt
    │   └── R_REW_9pos_avg.txt
    ├── parametrico1.peq
    ├── parametrico2.peq
    ├── parametrico2.peq
    ├── channels_peq.png
    ├── left_peq.png
    ├── right_peq.png
    ├── peqdump.txt
    ├── [presets.ini]
    └── [speaker]

A continuación comentamos **`resaltados`** los archivos que debemos incorporar en la carpeta y subcarpetas.

### Contenido de la subcarpeta de Fs 44100:

- La colección de archivos **`xxxx.pcm`** de `filtrado de cruce de vías` (o 'full range' para un sistema pasivo) para esta Fs=44100.
- El archivo **`brutefir_config`**: es complejo y podemos generarlo con la herramienta descrita más adelante.
- El archivo filters.ini es de uso interno, contiene la lista ordenada de todos los .pcm, es generado automáticamente por la herramienta referida. Sirve para referencia a la hora de confeccionar presets.ini. Muestra la ganancia de cada .pcm para comodidad.
- Archivos **`xxx.pcm`** de `drc`. Con el fin de ordenar los archivos y de posibilitar un nombrado intuitivo, los .pcm de drc se han separado en subcarpetas. Una herramienta interna genera un **symlink** para compatibilidad con el mecanismo original de selección de filtros drc (comando drc N, ver la Guia del servidor y comandos.pdf). Ese mecanismo está cubierto actualmente con el mecanismo de selección de presets de usuario que se explica en secciones anteriores.

El nombre de los archivos .pcm de las carpetas de drc deben empezar por L o R para identificar el canal.

### Contenido de la carpeta rew:

Esta carpeta es facultativa, resulta útil para descargar aquí los archivos de texto que definen un set de filtros paramétricos confeccionado con Room EQ Wizard.

Disponemos de la herramienta rew2ini.py para “traducir” estos archivos .txt a otro .peq (con estructura INI) adecuado para ser usado por el módulo PEQ de FIRtro.

### Contenido de la carpeta del altavoz:

**`presets.ini`** es el archivo de presets de ususario (debemos confeccionarlo siguiendo el ejemplo del anexo).

**`xxx.peq`** son archivos de ajustes de PEQ (EQ paramétrico) que estarán referidos en presets.ini. El nombre de estos archivos es facultativo, y podemos preparar tantos como queramos.

**`speaker`** este archivo contiene el calibrado de ganacia del altavoz para alcanzar el SPL de referencia en sala. También detalla los niveles de las curvas target de sala (room curves) que queremos aplicarle.

Aquí se encontrarán otros archivos como son las gráficas de los filtros (.png), o los volcados del ecualizador paramétrico (peqdump.txt).

### NOTAS: 

- La herramienta brutefir_config.py necesita que cada archivo de filtro .pcm se acompañe de otro .ini conteniendo la ganacia de ese filtro. Ese valor se trasladará al archivo de configuración del convolver Brutefir (brutefir_config). Ver más abajo los **comentarios sobre la ganancia del los FIR**. Esto es debido a que los archivos .pcm no pueden contener metadatos.

- Podemos tener tantos .pcm como deseemos, por ejemplo para evaluar distintos filtrados en el altavoz. La funcionalidad presets nos servirá para definir distintas combinaciones seleccionables al vuelo.
