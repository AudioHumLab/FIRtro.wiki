# Ajustes de la tarjeta de sonido (ALSA)

ALSA es el sistema de audio de bajo nivel en Linux, maneja los driver de las tarjetas y ofrece funciones básicas de audio.

El comando `cat /proc/asound/cards` lista las tarjetas de sonido ALSA de la máquina.

Para ajustar los niveles y switches de la tarjeta:

    alsamixer -D hw:MiTarjeta

![alsamixer](https://github.com/AudioHumLab/FIRtro/blob/master/doc/screenshots/alsamixer1.png)

- Llevar al máximo los sliders de `alsamixer` y delegar los ajustes niveles relativos de cada vía en `brutefir_config`.
- ATENCION: algunas tarjetas se quedan en mute `[MM]`, presionar M en el slider correspondiente para quitar el mute `[OO]`. FIRtro se ocupa de cargar un ajuste del mixer alsa en cada arranque.
- Se recomienda atenuar la vía de agudos con un atenuador de línea fijo y pasivo (antes del amplificador). Luego un ajuste fino en brutefir.

FIRtro al arranque hace uso del módulo `soundcards.py` que asegura la **correcta configuración del mixer ALSA** de la(s) tarjeta(s). Previamente debe haberse guardado dicha configuración correcta en un archivo para cada tarjeta:

    /home/firtro/audio/asound.MiTarjeta

Para ver y modificar los ajustes de la tarjeta

    alsamixer -D hw:MiTarjeta argumentos...

Para salvar la configuración de una tarjeta de sonido:

    alsactl --file /home/firtro/audio/asound.MiTarjeta store MiTarjeta

### El comando amixer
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
