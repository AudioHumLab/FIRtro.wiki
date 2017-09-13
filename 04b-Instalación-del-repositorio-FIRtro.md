# El directorio /home/firtro

Recordemos que el sistema FIRtro consiste en una estructura de carpetas y archivos alojados en el directorio home del usuario firtro.

## Estructura típica de archivos:
    /home/firtro
    |
    ├── audio          status, config (configuración modular), inputs, curvas de loudness, otros.
    ├── bin            ejecutables del sistema FIRtro
    ├── bin_custom     ejecutables auxiliares ad hoc definidos por el usuario
    ├── custom         otros archivos auxiliares ad hoc
    ├── doc
    ├── .install       contiene los scripts para instalar FIRtro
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
    └── tmp            carpeta cajón de sastre para contenidos de uso temporal

# Descarga del repositorio en la máquina FIRtro

Los archivos y carpetas los podemos descargar de la rama `master` del repo de GitHub.

## Descarga manual

Crearemos la carpeta temporal `/home/firtro/tmp` para desacargar el .zip del repositorio, y lo descomprimimos.  La instalación consistirá en la copia definitiva de todo lo bajado en `/home/firtro`

    mkdir -p /home/firtro/tmp
    cd /home/firtro/tmp
    wget https://github.com/AudioHumLab/FIRtro/archive/master.zip
    unzip master.zip

## Descarga automática

EL proceso de arriba puede realizarse con el script **`bajaFIRtro.sh`**, que podemos bajarnos por primera vez a nuestra máquina

    mkdir -p /home/firtro/tmp && cd /home/firtro/tmp
    wget https://raw.githubusercontent.com/AudioHumLab/FIRtro/master/.install/bajaFIRtro.sh && cd

Ahora podemos ejecutarlo

    sh tmp/bajaFIRtro.sh master

Llegados a este punto tendremos la última versión de FIRtro en **`~/tmp/FIRtro-master`**

# Instalación

Como se ha adelantado, la instalación se completa copiando todo lo que tenemos en `tmp/FIRtro-master/` en el directorio home de firtro.

## Instalación manual

    cp -R /home/firtro/tmp/FIRtro-master/* /home/firtro

Adicionalmente debemos asegurar ciertos permisos:

    chmod +x /home/firtro/bin/*
    chmod -R 755 /home/firtro/www/*
    chmod 666 /home/firtro/www/config/config*

En este momento podemos avanzar al [siguiente paso](https://github.com/AudioHumLab/FIRtro/wiki/04c-Primeros-ajustes,-puesta-en-marcha)

## Instalación automática:

Tras ejecutar `bajaFIRtro.sh` disponemos del siguiente script:

    sh tmp/actualizaFIRtro.sh master

**Nota:** deberemos responder **`N`** a la pregunta de `conservar las configuraciones actuales? [Y/n]`

# Actualización automática:

Lo primero será bajarnos la última versión

    sh tmp/bajaFIRtro.sh master

Y para actualizar:

    sh tmp/actualizaFIRtro.sh master 

Se ocupará de mantener nuestros archivos de configuración del sistema intactos si respondemos **`Y`** a la pregunta indicada arriba. 


