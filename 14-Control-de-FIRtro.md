# Control de FIRtro
La estructura cliente/servidor del sistema de control permite varias posibilidades:

## Control desde la línea de comandos

Desde una terminal local o remota (ssh), se pueden ordenar cambios al vuelo dialogando con el servidor

    control "comando parametros"

Los comandos disponibles están descritos en la **[Guía del servidor y de comandos.pdf](https://github.com/AudioHumLab/FIRtro/blob/master/doc/es/FIRtro%20-%20guia%20del%20servidor%20y%20de%20comandos.pdf)**:

Para los aficionados al terminal, en `/bin_custom.example` se proporcionan abreviaturas para lo más usual, por ejemplo `i mpd` selecciona la entrada mpd.

## Web de control de FIRtro

Basta abrir en un navegador la url 

    http://IP.DE.FIRTRO

## Control mediante infrarrojos (LIRC)

Es posible programar un mando a distancia convencional para recibir órdenes en un receptor de IR equipado en la máquina FIRtro, que serán traducidas a los comandos señalados arriba.

## Visualización del estado de FIRtro

### En un terminal

El comando `status` hará un volcado del archivo de estado en el terminal.

Si relanzamos el server en un terminal, podremos observar la evolución de FIRtro.

    sh bin_custom/server_restart.sh

### En un navegador (local o remoto)

La WEB de control muestra los ajustes del preamplificador y las gráficas de DRC.

### En un display LCD

Es posible equipar FIRtro con un display **[LCD](https://github.com/AudioHumLab/FIRtro/wiki/855-Display-LCD)**, por ejemplo para presentar cíclicamente los ajustes, la pista reproducida por MPD, etc.

