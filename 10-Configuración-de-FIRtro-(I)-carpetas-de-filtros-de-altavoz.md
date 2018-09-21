# Preparar los filtros en la carpeta del altavoz

Con el paquete de instalación se entregan tres ejemplos de configuraciones típicas:

    /home/firtro/lspk/ejemplo3vias/
    /home/firtro/lspk/ejemplo2vias/
    /home/firtro/lspk/ejemplo1via/

La carpeta del altavoz debe tener la siguiente estructura básica:

    /home/firtro/lspk/mialtavoz/
                           └── 44100/

Un ejemplo:

    firtro@firtro:~$ tree lspk/mialtavoz/
    lspk/mialtavoz/
    ├── 44100
    │   ├── brutefir_config
    │   ├── drc-1-L_prueba1.pcm
    │   ├── drc-1-R_prueba1.pcm
    │   ├── drc-2-L_prueba2.pcm
    │   ├── drc-2-R_prueba2.pcm
    … 
    …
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

- Archivos **`xxx.pcm`** de `drc`. El nombre de los archivos para drc debe ser del tipo `drc-N-Cdddddddd.pcm`, siendo `N` un secuencial `1` `2` etc, `C` es el canal (`L` o `R`) y `dddddd` es una cadena descriptiva opcional.

### Contenido de la carpeta rew:

Esta carpeta es facultativa, resulta útil para descargar aquí los archivos de texto que definen un set de filtros paramétricos confeccionado con Room EQ Wizard.

Disponemos de la herramienta rew2ini.py para “traducir” estos archivos .txt a otro .peq (con estructura INI) adecuado para ser usado por el módulo PEQ de FIRtro.

### Contenido de la carpeta del altavoz:

**`presets.ini`** es el archivo de presets de ususario (debemos confeccionarlo siguiendo el ejemplo del anexo).

**`xxx.peq`** son archivos de ajustes de PEQ (EQ paramétrico) que estarán referidos en presets.ini. El nombre de estos archivos es facultativo, y podemos preparar tantos como queramos.

**`speaker`** este archivo contiene el calibrado de ganacia del altavoz para alcanzar el SPL de referencia en sala. También detalla los niveles de las curvas target de sala (room curves) que queremos aplicarle.

Aquí se encontrarán otros archivos como son las gráficas de los filtros (.png), o los volcados del ecualizador paramétrico (peqdump.txt).

### NOTAS: 

- La herramienta `do_brutefir_config.py` necesita que cada archivo de filtro .pcm se acompañe de otro .ini conteniendo la ganacia de ese filtro. Ese valor se trasladará al archivo de configuración del convolver Brutefir (brutefir_config). Ver más abajo los **comentarios sobre la ganancia del los FIR**. Esto es debido a que los archivos .pcm no pueden contener metadatos.

- Podemos tener tantos .pcm como deseemos, por ejemplo para evaluar distintos filtrados en el altavoz. La funcionalidad presets nos servirá para definir distintas combinaciones seleccionables al vuelo.
