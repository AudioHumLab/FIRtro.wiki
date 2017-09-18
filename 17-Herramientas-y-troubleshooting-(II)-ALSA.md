# Ajustes de la tarjeta de sonido (ALSA)

ALSA es el sistema de audio de bajo nivel en Linux, maneja los driver de las tarjetas y ofrece funciones básicas de audio.

Para conocer la lista de tarjetas ALSA podemos usar el comando `cat /proc/asound/cards`, ejemplo:

    firtro@firtro:~$ cat /proc/asound/cards
     0 [DX             ]: AV200 - Xonar DX
                          Asus Virtuoso 100 at 0xee00, irq 16
     1 [PCH            ]: HDA-Intel - HDA Intel PCH
                          HDA Intel PCH at 0xfbff4000 irq 34
     2 [Device         ]: USB-Audio - USB Sound Device
                          USB Sound Device at usb-0000:00:1a.0-1.4, full speed
     3 [miniStreamer   ]: USB-Audio - miniStreamer
                          miniDSP miniStreamer at usb-0000:00:1a.0-1.3, full speed


Para ajustar los niveles y switches de la tarjeta:

    alsamixer -D hw:Device

![alsamixer](https://github.com/AudioHumLab/FIRtro/blob/master/doc/screenshots/alsamixer1.png)

- Llevar al máximo los sliders de `alsamixer` y delegar los ajustes niveles relativos de cada vía en `brutefir_config`.
- ATENCION: algunas tarjetas se quedan en mute `[MM]`, presionar M en el slider correspondiente para quitar el mute `[OO]`. FIRtro se ocupa de cargar un ajuste del mixer alsa en cada arranque.
- Se recomienda atenuar la vía de agudos con un atenuador de línea fijo y pasivo (antes del amplificador). Luego un ajuste fino en brutefir.

## Conservación de los ajustes de mezclador de las tarjetas

FIRtro al arranque leerá los ajustes del mezclador de cada tarjeta en archivos dedicados al efecto (son opcionales). **Estos archivos aseguran el arranque con ajustes correctos incluso después de una manipulación accidental de algún mezclador.**

Previamente debe haberse guardado dichos ajustes en un archivo para cada tarjeta:

    /home/firtro/audio/asound.TARJETA

Se puede usar el script **`bin/alsamixer_adjust`** para este propósito.

    firtro@firtro:~$ alsamixer_adjust
    
    (i) Se muestra el mixer de cada tarjeta para poder reajustarlo
        y guardar los ajustes en /home/firtro/audio/asound.TARJETA,
        que se usarán al arranque de FIRtro
    
        Uso:
        alsamixer_adjust.sh  all | <TARJETA>


También podemos hacerlo de forma manual, para ver y modificar los ajustes de la tarjeta

    alsamixer -D hw:TARJETA argumentos...

y para salvar la configuración:

    alsactl --file /home/firtro/audio/asound.TARJETA store TARJETA

Para recuperar una configuración:

    alsactl --file /home/firtro/audio/asound.TARJETA restore TARJETA

Esto último lo hace FIRtro en cada arranque.

## El comando amixer
Ver la documentación de `amixer` con el comando `man amixer`. Este comando es de bajo nivel y da acceso a todas las funciones que permite el driver ALSA sobre la tarjeta. Es interesante por ejemplo para los ajustes de reloj.

Cada tarjeta es diferente y por tanto son diferentes los controles disponibles en `amixer`. En general, las tarjetas de uso doméstico disponen de controles como 'Master', 'Front', etc, y las tarjetas de tipo profesional tienen controles del tipo 'ADC', 'DAC', etc...

El script `soundcards.py` gestiona funciones comunes del `amixer` alsa y funciones específicas de tarjetas profesionales con posibilidad de configurar la referencia de reloj (interna /externa), como por ejemplo la M-Audio 1010LT.

El archivo `~/audio/cards.ini` es leído por `soundcards.py` y permite:

- Definir ajustes de ciertos `scontrol` del `amixer` de una tarjeta. Actualmente, en caso de ser la `system_card` estos ajustes serán establecidos al arranque de FIRtro. Esto es de utilidad para el nivelado de vías, como se describe en apartados anteriores.
- Declarar las tarjetas profesionales con posibilidad de configurar la referencia de reloj (interna/externa).

Ejemplo:

    [proCards]
    cards = M1010LT

    [M1010LT]
    # Gains when FIRtro starts:
    'DAC',0 = -3.00dB
    'DAC',1 = -4.50dB
    'DAC',2 = -2.70dB
    'DAC',3 = -3.00dB
    'DAC',4 = -4.50dB
    'DAC',5 = -2.70dB
    'DAC',6 = -3.00dB
    'DAC',7 = -3.00dB