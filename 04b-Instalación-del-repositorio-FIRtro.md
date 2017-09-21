# El directorio /home/firtro

Recordemos que el sistema FIRtro consiste en una estructura de carpetas y archivos alojados en el directorio home del usuario firtro.

## Estructura típica de archivos:
    /home/firtro
    |
    ├── .mpdconf            Archivo de configuracion de MPD
    ├── .mplayer/           Carpeta de configuracion de Mplayer
    ├── audio/              status, config (configuración modular), inputs, curvas de loudness, otros.
    ├── bin/                Ejecutables del sistema FIRtro
    ├── bin_custom/         Ejecutables auxiliares ad hoc definidos por el usuario
    ├── bin_custom.example/ Algunos ejemplos de ejecutables auxiliares
    ├── custom/             Otros archivos auxiliares ad hoc
    ├── doc/
    ├── lspk/               Carpetas para cada altavoz
    |   ├── altavoz1/           archivo de presets, filtros opcionales IIR (PEQ)
    |   |   ├── 44100/              brutefir_config, filtros FIR para xover y drc
    |   |   └── 48000/              brutefir_config, filtros FIR para xover y drc
    |   └── altavoz2/           (idem)
    |       ├── 44100/
    |       └── 48000/
    ├── www/                Página web de control de FIRtro
    ├── LICENSE
    ├── README.md
    └── tmp/                Carpeta para contenidos de uso temporal y descargas,
                            AQUI se encuentra los ejecutables de instalación tras descargar FIRtro.

# Descarga del repositorio FIRtro en nuestra máquina

Los archivos y carpetas los podemos descargar de la _branch_ `master` de este repositorio GitHub.

## Descarga automática

Corre a cargo del script **`bajaFIRtro.sh`**, que podemos ejecutar como se explica en el [siguiente capítulo de la Wiki](https://github.com/AudioHumLab/FIRtro/wiki/04c-Instalaci%C3%B3n-automatizada#instalaci%C3%B3n-automatizada-de-firtro)

## Descarga manual

Crearemos la carpeta temporal `/home/firtro/tmp` para desacargar el .zip del repositorio, y lo descomprimimos.  La instalación consistirá en la copia definitiva de todo lo bajado en `/home/firtro`

    mkdir -p /home/firtro/tmp
    cd /home/firtro/tmp
    wget https://github.com/AudioHumLab/FIRtro/archive/master.zip
    unzip master.zip

Llegados a este punto tendremos la última versión de FIRtro en **`/home/firtro/tmp/FIRtro-master`**

# Instalación

Como se ha adelantado, la instalación se completa copiando todo lo que tenemos en `tmp/FIRtro-master/` en el directorio home de firtro.

## Instalación automática

Se describe [aquí](https://github.com/AudioHumLab/FIRtro/wiki/04c-Instalaci%C3%B3n-automatizada#instalaci%C3%B3n-de-firtro).

## Instalación manual

    cp -R /home/firtro/tmp/FIRtro-master/*  /home/firtro
    cp -R /home/firtro/tmp/FIRtro-master/.* /home/firtro

Adicionalmente debemos asegurar ciertos permisos:

    chmod +x /home/firtro/bin/*
    chmod +x /home/firtro/bin_custom/*
    chmod +x /home/firtro/bin_custom.example/*
    chmod -R 755 /home/firtro/www/*
    chmod 666 /home/firtro/www/config/config*

En este momento podemos avanzar al siguiente paso de [primeros ajustes y puesta en marcha](https://github.com/AudioHumLab/FIRtro/wiki/04c-Primeros-ajustes,-puesta-en-marcha).


## Actualización automática

Se describe [aquí](https://github.com/AudioHumLab/FIRtro/wiki/04c-Instalaci%C3%B3n-automatizada#3-mantenimiento-actualizaci%C3%B3n-de-firtro).
