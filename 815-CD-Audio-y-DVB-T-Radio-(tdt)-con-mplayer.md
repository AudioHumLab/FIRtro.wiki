El programa mplayer nos sirve para La reprodución de emisoras DVB-T. También puede reproducir CD Audio.

# 1. HW

## HW para CD audio

Necesitaremos un lector de CD o DVD, interno o externo.

## HW para DVB-T (tdt)

Podemos usar un pincho USB receptor de DVB-T como por ejemplo:

- AverMedia AverTV Volar HD2, USB `https://github.com/OpenELEC/dvb-firmware/blob/master/firmware/dvb-usb-it9135-02.fw`

- NPG Real HDTV Nano 3D `http://www.npgtech.com/multimedia/24-categoria-productos/multimedia/51-real-hdtv-nano-3d.html`

![NPG](https://github.com/AudioHumLab/FIRtro/blob/master/doc/screenshots/NPG%20HDTV%20Nano%203D.jpg)

(i) IMPORTANTE: estas tarjetas necesitan un firmware, ver:

`https://github.com/OpenELEC/dvb-firmware/blob/master/firmware`

Los archivos de FW de estas dos tarjetas se han incluido en el repositorio de FIRtro `custom/firmware`.

Podemos hacer un enlace o copiarlo en `/lib/firmware` para que sea reconocido por nuestro sistema Linux:

    sudo ln -s /home/firtro/custom/firmware/dvb_nova_12mhz_b0.inp /lib/firmware/

# 2. Módulos del kernel para DVB-T

Comprobaremos si ya está cargado el módulo smsdvb:

    $ lsmod | grep dvb
    smsdvb                 10135  0 
    dvb_core               81168  1 smsdvb
    smsmdtv                35301  2 smsdvb,smsusb

Si fuera necesario habría que indicarlo en el archivo `/etc/modules` de carga de módulos del sistema:

    sudo echo '# Carga el modulo para tarjetas DVB' >> /etc/modules
    sudo echo 'smsdvb' >> /etc/modules

Al pinchar el receptor TDT en un puerto usb podremos comprobar que el sistema lo reconoce:

    $ dmesg | tail
    [ 9339.333046] usb 1-1.5: New USB device found, idVendor=187f, idProduct=0201
    [ 9339.333088] usb 1-1.5: New USB device strings: Mfr=1, Product=2, SerialNumber=0
    [ 9339.333107] usb 1-1.5: Product: MDTV Receiver
    [ 9339.333123] usb 1-1.5: Manufacturer: MDTV Receiver
    [ 9339.334971] smsusb:smsusb_probe: board id=3, interface number 0
    [ 9339.826931] DVB: registering new adapter (Siano Nova B Digital Receiver)
    [ 9339.828030] usb 1-1.5: DVB: registering adapter 0 frontend 0 (Siano Mobile Digital MDTV Receiver)...
    [ 9339.828408] smsdvb:smsdvb_hotplug: DVB interface registered.
    [ 9339.828426] smsmdtv:smscore_init_ir: IR port has not been detected
    [ 9339.828441] smsusb:smsusb_probe: Device initialized with return code 0


# 3. SW reproductor `mplayer`

    sudo apt-get install mplayer

Recomendamos el uso de **mplayer** en lugar de **mplayer2** ya que este último ha quedado sin mantenimiento.

Configuración de usuario:

    mkdir /home/firtro/.mplayer
    nano /home/firtro/.mplayer/config


        # Write your default config options here!
        
        # NOTA: mplayer automáticamente resamplea si es necesario, ademas la Fs se controla en initfirtro.py
        # Resample the sound to 44100Hz
        #af=resample=44100:0:2
        
        # NOTAS para FIRtro2
        # - El nombre de puerto en jack depende del perfil (tdt/cdda)
        # - No indicamos puertos de destino, para que no se autoconece en jack
        #   al arrancar o al resintonizar aunque no esté seleccionado como entrada.
        #ao=jack:name=mplayer:port=brutefir
        
        [tdt]
        ao=jack:name=mplayer_tdt:noconnect
        
        [cdda]
        ao=jack:name=mplayer_tdt:noconnect
        

Crear los archivos especiales fifo que servirán para enviar órdenes a mplayer:

    mkfifo /home/firtro/cdda_fifo
    mkfifo /home/firtro/tdt_fifo

# 4. SW: aplicaciones para DVB

    sudo apt-get install dvb-apps w-scan

Creamos el directorio de configuración de mplayer para el usuario firtro:

    mkdir /home/firtro/.mplayer

Editamos el archivo de configuración de mplayer `/home/firtro/.mplater/config`:

    #Profile para la tarjeta DVB:
    [tdt]
    # OjO no definir aquí el puerto, se encarga initfirtro.py
    # ao=jack:name=tdt:port=brutefir
    # NOTA: mplayer automáticamente resamplea si es necesario
    # Resample the sound to 44100Hz 
    #af=lavcresample=44100:16:1:11 
    #af=resample=44100:0:2 

## 4.1. Escaneo de los canales DBV-T (tdt)

Buscamos canales y los guardamos en un archivo

    w_scan -ft -cES -M > /home/firtro/.mplayer/channels.conf

Notas:  

    X = czap/tzap/xine channels.conf
    x = "initial tuning data" for Scan
    G = Gstreamer dvbsrc Plugin
    k = channels.dvb for Kaffeine
    L = VLC xspf playlist (experimental)
    M = mplayer format, similar to X

Más info: http://linuxtv.org/wiki/index.php/W_scan

## 4.2. Reproducción de un canal

Normalmente reproduciremos los canales con los scripts que se explican en la Guía del usuario. Podemos 
probar la reproducción de forma manual:

    mplayer dvb://'Radio Nacional'

# 5. Reproducción de CD Audio

Editamos el archivo de configuración de mplayer `~/.mplater/config`:

    # Profile para el lector de CDs: 
    [cdda] 
    # OjO no definir aquí el puerto, se encarga initfirtro.py
    # ao=jack:name=cdda:port=brutefir
    # NOTA: mplayer automáticamente resamplea si es necesario
    # Resample the sound to 44100Hz 
    #af=lavcresample=44100:16:1:11 
    #af=resample=44100:0:2 
    cdrom-device=/dev/sr0 
    # PROBAR VALORES:
    cdda=speed=2
    cdda=paranoia=0 
    cache=4000
    cache-min=30
    # nota: cache-min indica percentage

Para reproducir un disco CD:

    mplayer cdda:// -profile cdda 
