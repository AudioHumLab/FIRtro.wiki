# 1. El SO Linux y creación del usuario 'firtro'

Ver el primer apartado de [04a](https://github.com/AudioHumLab/FIRtro/wiki/04a-Instalaci%C3%B3n-de-Linux-y-paquetes-de-SW#1-so-linux) en la Wiki.

# 2. Instalación automatizada de FIRtro

Ejecutamos en un terminal los tres comandos siguientes:

    mkdir -p /home/firtro/tmp && cd /home/firtro/tmp
    wget https://raw.githubusercontent.com/AudioHumLab/FIRtro/master/.install/bajaFIRtro.sh && cd
    sh tmp/bajaFIRtro.sh master

Nota: podemos indicar otra _branch_ en lugar de `master` al ejecutar `tmp/bajaFIRtro.sh`

Llegados a este punto tendremos la última versión de FIRtro en `/home/firtro/tmp/FIRtro-master`, lista para ser instalada.

## Ajustes del SO para el usuario 'firtro' y paquetes de SW necesarios

Ejecutamos en el terminal el siguiente comando:

    sh tmp/paquetes-y-entornoFIRtro.sh

Esto llevará un tiempo... y deberemos estar pendientes para responder **`Y`** en las sucesivas preguntas para instalar los paquetes.

**NOTA:** necesitaremos permisos de administrador para poder instalar paquetes SW, ver lo relativo a la **creación del usuario 'firtro'**.

## Instalación de FIRtro

Ejecutamos en el terminal el siguiente comando:

    sh tmp/actualizaFIRtro.sh master

Si es la primera vez que lo instalamos, responderemos `N` a la pregunta `ATENCION: deseas conservar las configuraciones actuales? [Y/n]`

Nota: aquí también podemos indicar otra _branch_ que hayamos descargado, en lugar de `master`.

# 3. Mantenimiento: actualización de FIRtro

Basta con volver a ejecutar los scripts de bajada y de actualización, indicando `master` o el nombre de la _branch_ que deseemos.

    sh tmp/bajaFIRtro.sh master
    sh tmp/actualizaFIRtro.sh master

Si queremos **CONSERVAR LOS AJUSTES** de nuestro FIRtro, responderemos `Y` a la pregunta `ATENCION: deseas conservar las configuraciones actuales? [Y/n]`

### FAQ: errores tras la actualización

Un error probable es que el nuevo archivo de configuración del sistema `audio/config` disponga de nuevas opciones. Si es el caso, deberemos fijarnos en las nuevas opciones de `audio/config.example` para incorporarlas al archivo `audio/config` que ya teníamos en nuestro sistema.

Otro posible error (poco probable) es que ocurra algo parecido por haber nuevas opciones en el archivo de estado `audio/status`, si fuera el caso lo revisaremos tomando como referencia `audio/status.example`.

