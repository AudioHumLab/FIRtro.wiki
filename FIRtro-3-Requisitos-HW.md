Un PC compatible, preferiblemente “fanless” o con la utilidad fancontrol si fuera necesario, o un micro ordenador por ejemplo Raspberry Pi.

Disco duro es preferible SSD por la rapidez de encendido del sistema.

Un teclado, ratón y monitor son opcionales y solo son indispensables en el momento de instalación del S.O.

Tarjeta de sonido multicanal a elegir, compatible con ALSA (http://www.alsa-project.org/main/index.php/Matrix:Main). 

Eligiremos la tarjeta de sonido con canales suficientes para manejar las vías de nuestro sistema de altavoces.

Para un altavoz pasivo basta con una tarjeta stereo de calidad, por ejemplo usb.

Se admite el uso de varias tarjetas de sonido si se desea más conectividad, serán remuestreadas para alcanzar la tarjeta principal del sistema en Jack (esto consume %CPU). ALSA proporciona las utilidades alsa_in y alsa_out para este propósito, pero aquí se prefire usar el software zita-ajbridge (ALSA to JACK bridge) proporcionado con licencia GPL por Fons Adriaensen (http://kokkinizita.linuxaudio.org/linuxaudio).

Algunas tarjetas (como ECHO Gina 3G) necesitan un FW específico para que los modulos del kernel funcionen, que hay que localizar al margen de lo que se proporciona de serie en el S.O. 