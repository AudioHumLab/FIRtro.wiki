# El directorio /home/firtro

Recordemos que el sistema FIRtro consiste en una estructura de carpetas y archivos alojados en el directorio home del usuario firtro.

Los archivos y carpetas los podemos descargar de la rama `master` del repo de GitHub, crearemos la carpeta temporal **`/home/firtro/tmp`** para desacargar el repositorio y después los copiaremos a **`/home/firtro`**

    $ mkdir /home/firtro/tmp
    $ cd /home/firtro/tmp
    $ wget https://github.com/AudioHumLab/FIRtro/archive/master.zip
    $ unzip master.zip
    $ cp -R FIRtro-master/* /home/firtro
    $ cd /home/firtro

# Veamos la estructura
    /home/firtro
    |
    ├── audio          status, config (configuración modular), inputs, curvas de loudness, otros.
    ├── bin            ejecutables del sistema FIRtro
    ├── bin_custom     ejecutables auxiliares ad hoc definidos por el usuario
    ├── custom         otros archivos auxiliares ad hoc
    ├── doc
    ├── lspk           carpetas para cada altavoz
    |   ├── altavoz1       archivo de presets, filtros opcionales IIR (PEQ)
    |   |   ├── 44100          brutefir_config, filtros FIR para xover y drc
    |   |   └── 48000          brutefir_config, filtros FIR para xover y drc
    |   └── altavoz2       etc
    |       ├── 44100
    |       └── 48000
    ├── www            página web de control de FIRtro
    ├── LICENSE
    ├── README.md
    └── tmp



