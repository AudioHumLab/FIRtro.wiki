# Anexo. Control de un módulo de relés

Podemos desear controlar el encendido y apagado de los amplificadores mediante un módulo de relés, por ejemplo si disponemos de una máquina FIRtro de bajo consumo que siempre está encendida, como una Raspberry PI.

Veamos algunos ejemplos:

## Módulo de relés USB low cost

![usb relay 2 jpg](https://github.com/AudioHumLab/FIRtro/blob/master/doc/screenshots/usb%20relay%202.jpg)
![regleta con reles lowcost](https://github.com/AudioHumLab/FIRtro/blob/master/doc/screenshots/regleta-lowcost-con-reles.jpg)
![wiring](https://github.com/AudioHumLab/FIRtro/blob/master/doc/screenshots/regleta-lowcost-cableado.jpg)

Este módulo de relés se controla con el software `usbrelay` disponible en:
**https://github.com/darrylb123/usbrelay**

La regleta de la foto se ha intervenido según el esquema del dibujo.

El segundo y tercer zócalos están gobernados por el relé 1 en el circuito NO (normally OPEN), por tanto no tiene tensión en reposo. Ahí van enchufados sendos altavoces activos.

El primer zócalo está gobernado por el relé 2 en el circuito NC (normally closed), por tanto tiene tensión con el circuito en reposo. Ahí se puede conectar por ejemplo una Raspberry Pi.

El script `bin_custom/ampli.sh` actualmente solo gobierna el relé 1, pero se puede adaptar facilmente para gobernar ambos relés si fuera de interés.

Deberemos compilar el binario usbrelay según las instrucciones de arriba y lo podremos usar con el script que se facilita a modo de ejemplo en **`/home/firtro/bin_custom.example/ampli.sh`**

Podemos optar por usar el binario ya compilado para Raspberry Pi 2/3 que está disponible en

`/home/firtro/bin_custom.example/rpi3/usbrelay`

además deberemos instalar una librería ejecutando 

`sudo apt install libhidapi-libusb0`

Es necesario habilitar permisos de acceso a USB para el grupo `dialout`:

    /etc/udev/rules.d/50-usb.rules
        # allow access to usb devices for users in dialout group
        SUBSYSTEM=="usb", MODE="0666", GROUP="dialout"

E incluir al usuario `firtro` en dicho grupo

    sudo usermod -G dialout -a firtro

Reiniciar.

## Modulo de relés "4 Channel USB/Wireless Relay Module TOSR04"

![TOSR04](https://github.com/AudioHumLab/FIRtro/blob/master/doc/screenshots/4%20Channel%20USB-Wireless%20Relay%20Module%20TOSR04.jpg)

Lo podemos controlar con el script **`~/bin_custom/reles.py`**. 

El script usa el [controlador del módulo TOSR04](https://github.com/amorphic/tosr0x) publicado [aquí](https://github.com/amorphic/tosr0x). El controlador `tosr0x.py` ya está incluido en `~/bin_custom`.

Es necesario disponer del módulo `pyserial` de Python:

    sudo apt install python-pip # gestor de paquetes de Python, probablemente ya instalado.
    sudo pip install pyserial

Es necesario habilitar permisos de acceso a USB para el grupo `dialout`:

    /etc/udev/rules.d/50-usb.rules
        # allow access to usb devices for users in dialout group
        SUBSYSTEM=="usb", MODE="0666", GROUP="dialout"

E incluir al usuario `firtro` en dicho grupo

    sudo usermod -G dialout -a firtro

### Ejemplo de uso

Un ejemplo de uso lo podemos ver en el script `~/bin_custom/alarmclock.sh` como se detalla en la **[Wiki](https://github.com/AudioHumLab/FIRtro/wiki/825-Tareas-programadas-(beta)#tarea-de-despertador-alarmclockpy)**

## Regleta USB de enchufes 'EnerGenie EG-PMS2'

![EnerGenie EG-PMS2](https://github.com/AudioHumLab/FIRtro/blob/master/doc/screenshots/EnerGenie%20EG-PMS2.JPG)

Es controlada por el script **`~/bin_custom/regleta.py`**.

### Configuración:

1) Instalar el controlador estandar con `apt-get install sispmctl`.

2) Preparar el demonio **`/etc/init.d/regleta.d`**

(NOTA: ajustar cada toma con `-o` para ON o `-f` para OFF según deseemos al arranque de FIRtro)

    #! /bin/sh
    ### BEGIN INIT INFO
    # Provides:          Regleta
    # Required-Start:    $all
    # Required-Stop:     $all
    # Default-Start:     2 3 4 5
    # Default-Stop:      0 1 6
    # Short-Description: regleta de 220V
    # Description:       Gestion del encendido y apagado en la regleta de 220V
    ### END INIT INFO
    
    # /etc/init.d/regletad
    # Some things that run always
    touch /var/lock/regletad

    # Carry out specific functions when asked to by the system
    delay=2

    case "$1" in
        start)
            sispmctl -o 1
            sleep $delay
            sispmctl -f 2
            sleep $delay
            sispmctl -o 3
            sleep $delay
            sispmctl -o 4
        ;;
        stop)
            sispmctl -f 4
            sleep $delay
            sispmctl -f 3
            sleep $delay
            sispmctl -f 2
            sleep $delay
            sispmctl -o 1
        ;;
        *)
            echo "Uso: /etc/init.d/regletad {start|stop}"
            exit 1
        ;;
    esac
    exit 0

3) OBSOLETO Añadir una regla en **`/etc/udev/rules.d/45-regleta.rules`** 

    En base a la información de `lsusb`:
    
    > Bus 001 Device 008: ID 04b4:fd13 Cypress Semiconductor Corp.
    
    Insertamos la regla en `45-regleta.rules`, damos permisos para cualquier usuario del grupo generico 'regleteros'
        
    `ATTRS{idVendor}=="04b4",ATTRS{idProduct}=="fd13", SUBSYSTEMS=="usb", ACTION=="add",MODE="0666",GROUP="regleteros"`

4) OBSOLETO Crear el grupo `regleteros`, añadiendo al usuario `firtro` y al usuario `www-data` de `apache2` parra poder usar la regleta de enchufes desde la página web:

    `sudo addgroup MIUSUARIO regleteros`
    `sudo addgroup firtro regleteros`
    `sudo addgroup www-data regleteros`


NUEVO en Debian >= 12 el paquete `sispmctl` crea un el grupo `sispmctl` al que tenemos que añadir nuestro usuario:

    sudo usermod -aG sispmctl <your_username>


5) Activar el demonio (servicio) en el arranque:

    `sudo update-rc.d regletad defaults`

### Control de la regleta:

El script de control **`~/bin/regleta.py`**

    > regleta.py --help
 
        Script para gestionar la regleta USB de enchufes 'EnerGenie EG-PMS2'
    
        Uso: regleta.py  [cambia | on | off]  [#toma ...] | all]  [--help]
             sin argumentos muestra el estado
         
        NOTA:  se lee un archivo INI con la sección [regleta] que 
               etiqueta las clavijas de la regleta:
               /home/firtro/custom/userconfig.ini
 