# Display LCD 

FIRtro puede mostrar diversa información en un display LCD, por ejemplo

- Estado del FIRtro
- Reproducción en curso de MPD (o de Mopidy conectado a Spotify)
- Estado de la CPU, temperaturas, etc...

![LCD_status]( https://github.com/AudioHumLab/FIRtro/blob/master/doc/screenshots/LCD_status_p.jpg )
    
## Arquitectura

La pantalla LCD está implementada de forma estandar en Linux. Se trata de una arquitectura clientes / servidor, implementada en el paquete **`lcdproc`**:

- Un servidor maneja el LCD, normalmente se pone en funcionamiento al arranque de la máquina Linux. El proceso servidor se denomina **`LDCd`**, viene incluido en el paquete. Se proporcionan facilidades de **presentación de texto, normalmente en 4 líneas de anchura 20 caractere**s. NO se proporcionan facilidades gráficas.

- Los clientes pueden enviar información al servidor que irá mostrando las pantallas sucesivamente, a intervalos configurables. El paquete incluye el programa cliente del mismo nombre **`lcdproc`**, que se ocupa de mandar al servido información diversa (un reloj, %CPU, etc...)

## 1. Hardware

**@amr** ha realizado una PCB variante de la placa de **[USB4ALL](http://www.sprut.de/electronic/pic/projekte/usb4all/usb4all_en.html)**, a la que se conecta el LCD. El LCD es un módulo compatible con hd44780, estándar de facto, de fácil disponibilidad. La PCB USB4ALL es esencialmente un microcontrolador PIC con conexión paralelo para el LCD y una conexión USB para FIRtro.

Notas:

- El módulo usb4all se puede usar como una tarjeta de E/S generica, puede ser de utilidad para otras aplicaciones.
    
- El cable multivía de unión entre la placa USB4ALL y el LCD no dede exceder de unos 40cm, ello provocaría errores en las señales. En todo caso si se integran ambas placas en una cajita, dicho cable de cinta bastará con unos 10 cm.
    
- El LCD necesita una tensión de ajuste de contraste. Se puede montar un trimmer al aire en el cable multivía que une las placas.  Otra opción es modificar la placa USB4ALL de @amr. Hay una vía del 'bus B' de la placa usb4all que no se usa. Se puede llevar por ahí la tensión de contraste. Se monta un trimmer de unos 10K en el lugar del condensador que va entre +5 y GND, cerca del 'bus B'. El condensador pasa a ir soldado por abajo. Se saca el cursor del trimmer  hacia la vía no usada, claro que cortando la pista impresa que viene del PIC. Ver fotos. También se podría montar el trimmer en la propia placa del LCD llevando el cursor al pin 3 de la placa LCD. Ver apartado 5.8 en http://www.sprut.de/electronic/pic/projekte/usb4all/usb4all_10_en.pdf

- El driver usb4all de lcdproc soporta el control del backlight, incluso del contraste. Habría que independizar la alimentación (es fácil, debe tener un jumper por soldadura) y ver a donde hay que mandarlo. O encenderlo a mano con un pulsador, pero queda más arcaico.
    
Una vez montadas las placas, podemos verificar pinchándolo a un puerto USB del FIRtro con el comando:
    
        ~$ lsusb
        Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
        ...
        ....
        Bus 003 Device 003: ID 04d8:000a Microchip Technology, Inc. CDC RS-232 Emulation Demo

## 2. Firmware (actualización del PIC a modo MCD)

Hay dos formas de hacer funcionar USB4ALL, modo CDC, donde se comporta y se maneja como un puerto serie, y modo MCD, donde el dispositivo se maneja via USB con una serie de rutinas específicas.

Utilizaremos el modo MCD ya que **lcdproc** (*) soporta dicho modo y da mas juego.
    
Si el microcontrolador es nuevo, necesitaremos grabar el bootloader con un programador. Este programa nos permitirá poder cambiar o actualizar el firmware a través del propio puerto USB sin tener que quitar el microprocesador. Ver instrucciones en la documentación usb4all_10_en.pdf

Una vez tengamos el bootloader grabado, podemos ya poner el micro en su zócalo. Para activar el bootloader, usaremos jumper JP1. Basta tenerlo puenteado tan solo durante el conexionado al puerto USB del PC. Ello hace que el PIC se ponga en modo de recibir un nuevo firmware. JP1 es el 'conector' de 2 pines más cercano al pin 1 del PIC.
    
Debe ser un PC Windows :-( El proceso se detalla en los puntos 9.1.2 y 9.1.3 del manual, usb4all_10_en.pdf. Las herramientas necesarias estan en `misc/usb4all/usb4all_v10.zip` que deberemos descargar en un PC Windows:

    bootloader_5   ->   Microchip Custom Driver
    USBoot-Windows ->   Software para cargar el firmware
    usb4all-mcd    ->   Firmware, para la placa USB4ALL de Alberto usar el de 40 pines

**Nota:** Atención al conectarlo a Windows, nos solicitará un driver, hay que indicarle que use el existente en la carpeta "bootloader_5" que habremos descomprimido. EN W7 y W10 si nos da problemas al instalarlo, debemos deshabilitar el uso obligatorio de drivers firmados.

### Primera prueba

Una vez cargado el firmware, dentro de la carpeta USBtest-Windows hay un programita para verificar que funciona, te permite inicializar el lcd y escribir cosas.
    
Si no funcionara ese programita de Windows, se puede probar desde Linux ejecutando el programa `bin/server_lcdproc.py` podremos escribir mensajes en la pantalla LCD. Este programa es usado por FIRtro para mostrar el estado. Nota: es necesario que esté corriendo el server LCDd, ver cómo más abajo.

## 3. Software principal: paquete `ldcproc`

Este paquete incluye el server, un proceso llamado **`LCDd`**.

Necesitaremos la version del paquete >= 0.5.6, que es la que soporta el USB4ALL. Consultamos la versión disponible en nuestro sistema, por ejemplo en Debian 9.1 (stretch):

    firtro@firtro:~ $ apt list lcdproc
    Listing... Done
    lcdproc/stable 0.5.7-7 armhf

### 3.1 Si el paquete disponible es 0.5.6 o 0.5.7

Lo instalamos desde el repositorio de Debian:

    sudo apt-get install lcdproc

Configurar el servidor en el archivo **`/etc/LCDd.conf`** para usar el driver USB4ALL como se describe más abajo.

Se proporciona un archivo de configuracion en `.install/etc/LCDd.conf` que podremos copiar en `/etc/`:

    sudo cp .install/etc/LCDd.conf /etc/

Ahora ya podemos lanzar el server del LCD que atenderá conexiones de clientes

    sudo LCDd

Esto normalmente se ejecutará al arranque de la máquina, ver cómo más abajo.

### 3.2 Si el paquete disponible no es 0.5.6 o 0.5.7 hay que compilar.

**Actualización** 2018: las nuevas versiones > 0.5.7 de paquetes Debian no integran *usb4all*
   
Bajar fuentes 0.5.7 y compilar:

https://sourceforge.net/projects/lcdproc/files/

Antes de nada, tenemos dos opciones. Compilar y ejecutar el server a voluntad en ese directorio, o bien compilar e instalar para que los ficheros se copien en los directorios de sistema predeterminados, pudiendo dejar el server como un servicio.

Los pasos básicos serían:

1. Paquetes que necesitaremos para compilar (puede que ya los tengamos):
    build-essential
    pkg-config
    libncurses-dev
    libusb
    libusb-dev
    libfreetype6-dev

2. Descomprimimos los fuentes de lcproc, por ejemplo en /usr/local/bin/lcdproc.
  
3. Nos situamos en ese directorio y lo configuramos. En principio solo para soportar el USB4ALL

    ```
    ./configure --prefix=/usr/local --enable-drivers=hd44780
    make
    ```

Lo del --prefix solo hay que tenerlo en cuenta si vamos a realizar la instalación en /usr/local de la máquina (make install). Conviene tomar nota de lo que queda instalado ahí.

4. Editar el fichero LCDd.conf e incluir lo siguiente:

```
# En la seccion server añadir el Driver a usar
[server]
DriverPath=/xx/xxx/xxxx/server/drivers/
Driver=hd44780

# Añadir una sección para nuestro driver Hitachi HD44780
[hd44780]
ConnectionType=usb4all
```

NOTA: Es necesario el slash / al final de la línea DriverPath

Más info: [lcdproc.sourceforge.net](http://lcdproc.sourceforge.net/docs/current-user.html) NUEVO site: [github.com/lcdproc](https://github.com/lcdproc/lcdproc)

5. Ejecutar el server recién compilado:

    ./server/LCDd -c LCDd.conf

6. Y probar con un cliente:

    ./clients/lcdproc K   (mostrará un reloj)

Vale, si llegamos hasta aqui y funciona, ya hemos pasado lo peor!!

### 3.3 usb4all needs USB permissions

Prepare `/etc/udev/rules.d/50-usb.rules`

    # allow access to usb devices for users in dialout group
    SUBSYSTEM=="usb", MODE="0666", GROUP="dialout"

And include your user into the `dialout` group:

    sudo usermod -G dialout -a firtro


## 4. Sotfware de clientes

### 4.1 Información de la máquina

El propio paquete incluye el cliente **`lcdproc`** que podemos lanzar para mostrar carga de %CPU, etc.

### 4.2 Información del audio de FIRtro    

A cargo de `bin/server_lcdproc.py`, que entrará en funcionamiento si lo habilitamos en `audio/config`.

Podemos ver una imagen de ejemplo al inicio de esta página.

### 4.3 Información del reproductor MPD

Muestra el estado de MPD (o de MOPIDY): a cargo del paquete **mpdlcd** de Python. Se puede habilitar en `audio/config`.
    
NOTA: se requiere la instalación de `mpdlcd` desde **pip** que es el catálogo de paquetes Python https://pypi.python.org/pypi/mpdlcd

    # Necesitamos pip (normalmente ya está instalado en FIRtro)
    sudo apt-get install python-pip
    sudo apt-get install python-mpd
    sudo install mpdlcd

El ejecutable se instalará en `/usr/local/bin/mpdlcd`, y el fichero de configuracion en `/etc/mpdlcd.conf`. También se incluye un script para `initd` pero aquí no lo usaremos, FIRtro se encarga de inicar este cliente.

### 4.4 Información del reproductor Spotify de escritorio

Si usamos FIRtro en una sesión de escritorio (atendida o desatendida **'black box'**), es posible correr un cliente de Spotify que podremos escuchar gracias al puerto de Pulseaudio en Jack. Adicionalmente este cliente Spotify puede ser gestionado desde otro dispositivo conectado a nuestra cuenta Spotify como un smartphone, tablet o notebook, sin necesidad de acceder al escritorio de FIRtro.

Esta funcionalidad queda a cargo del script `spotify2lcd.py` que se puede habilitar en `audio/config`.

Muestra el artista, album y pista, y el estado (playing/paused) de un cliente gráfico Spotify de un sistema con escritorio.

## 5. Arranque/parada del LCD en la máquina Linux.

### Arranque en Systemd

Actualmente se usa Systemd. Es necesario crear la 'unit' `lcdd.service` para que el sistema conozca el servicio. Se proporciona un [archivo](https://github.com/AudioHumLab/FIRtro/blob/lcd_big/.install/etc/systemd/system/lcdd.service) para declarar la unit en nuestro sistema, que copiaremos en `/etc` y activaremos:

    sudo cp /home/firtro/.install/etc/systemd/system/lcdd.service /etc/systemd/system/
    sudo systemctl enable lcdd.service
    sudo systemctl start lcdd

### Arranque en SystemV

En Linux basados en Debian version < 8 sería posible incluir la orden **`LCDd`** en el archivo **`/etc/rc.local`** que permite el autoarranque de ciertos programas de usuario.

### Arranque controlado desde `/etc/init.d/firtro`

Estos dos script arrancan/paran el server, y el cliente lcdproc (carga CPU)

        /usr/local/bin/startlcdproc
        /usr/local/bin/stoplcdproc

A su vez estos script se llaman desde **`/etc/init.d/firtro`**, que es el servicio encargado de arrancar y parar FIRtro al inicio y apagado del sistema, ver en [Wiki](https://github.com/AudioHumLab/FIRtro/wiki/15-Autoarranque-de-FIRtro-en-el-encendido#autoarranque-en-una-m%C3%A1quina-dedicada-sin-escritorio-black-box)

### Pantalla del LCD en reposo

![standby](https://github.com/AudioHumLab/FIRtro/blob/master/doc/screenshots/LCD_standby_p.jpg)