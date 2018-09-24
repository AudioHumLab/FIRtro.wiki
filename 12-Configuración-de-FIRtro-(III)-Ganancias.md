# Comentarios sobre la cadena de ganancias y el nivelado de vías.

Este asunto sería objeto de una guía de diseño de sistemas de altavoces activos que excede este texto. Haremos una simple reseña en lo que respecta a 

    `lspk/MiAltavoz/brutefir_config.ini`
    `lspk/miAltavoz/44100/brutefir_config`

Son numerosos los posibles puntos de ajuste de ganacia a nivel de vía:

1. La ganacia de cada filtro FIR (cargado en cada declaración `coeff`)
2. La ganancia de cada etapa 'filter' de Brutefir (etapas de convolución usadas para xover o para drc)

   IMPORTANTE: La salida de Brutefir no deberá exceder los 0 dBFS

3. La atenuación de cada canal de la tarjeta de sonido (`alsamixer`) (*)
4. Atenuadores fijos de linea antes del amplificador de cada vía.
5. La propia ganancia del amplificador de la vía.
6. Posible “lpad” antes de un tweeter.
7. La sensibilidad del propio driver.
8. La ganancia in room de un altavoz de graves (la influencia del espacio de radiación pared (2pi) +6dB, pared y suelo (pi) +12dB, o rincón (pi/2) +18dB.

Cuando diseñamos el firtro FIR de corte de una vía con DSD tomamos nota de la ganancia relativa de cada firtro y la incorporamos en la sección `coeff` de Brutefir que cargará dicho filtro, de manera que la convolución resulte equilibrada, ver comentarios más abajo.

Lo ideal sería que las salidas de Brutefir “vean” una ganacia SPL similar en todas las vías conectadas, es más que esta homogeneidad sea vista desde la propia tarjeta de sonido, dejando en ésta todos los canales a 0 dB para tener la mejor S/N posible de los DAC (*).

### (*) IMPORTANTE el ajuste del mixer de la tarjeta de sonido
Ver [aqui](https://github.com/AudioHumLab/FIRtro/wiki/17-Herramientas-y-troubleshooting-(II)-ALSA) para revisar el mixer de las tarjetas.

El equilibrio de ganancia SPL de todas las vías se debe conseguir preferiblemente jugando con los factores desde el punto 4 en adelante, aunque en la práctica no siempre es posible.  El nivelado de vías lo verificaremos con medidas semianecoicas (exentas de la influencia de la sala).

## Ajustes en Brutefir:

Podemos ajustar las salidas `filter` de Brutefir. El siguiente ejemplo corresponde al filtro de salida de un tweeter, en el que se ha necesitado atenuar 4.7 dB e invertir su polaridad.

    filter "f_hi_L" {
        from_filters: "f_drc_L";
        to_outputs:   "hi_L"/4.7/-1;
        coeff:        "c_lp-hi_0";
    };

Los ajustes de atenuación y polaridad expuestos arriba se pueden configurar en el archivo `lspk/MiAltavoz/brutefir_config.ini` para que la herramienta `do_brutefir_config.py` genere automáticamente el complejo archivo `brutefir_config` en la subcarpeta de la FS.

## Ajustes en los DAC de la tarjeta de sonido:

También podemos usar ganancias de los DAC distintas de 0 dB, las podemos definir en una sección INI del archivo `~/audio/cards.ini`, por ejemplo:

    [M1010LT]
    # Gains when FIRtro starts:
    'DAC',0 = -3.00dB
    'DAC',1 = -3.00dB
    'DAC',2 = -2.50dB
    'DAC',3 = -2.50dB
    'DAC',4 = -4.30dB
    'DAC',5 = -4.30dB
    'DAC',6 = -0.00dB
    'DAC',7 = -0.00dB

# Comentarios sobre la ganacia de los FIR diseñados

En cuanto a los pcm de filtros FIR de cruce de vía (también los FIR de drc), éstos tienen una ganancia intrínseca que pudiera ser positiva, dependiendo de cómo se hayan confeccionado, incurriendo entonces en clipping digital a la salida del convolver si no se atenúa de forma controlada. DSD proporciona un valor de ganacia para cada filtro calculado. Ese valor debe trasladarse al parámetro `attenuation` de cada `coeff` declarado en `brutefir_config`, al objeto de que la convolución de ese `coeff` con la señal no resulte en una **salida > 0 dBFS**.

Podemos reflejar ese valor en un archivo .INI acompañando a cada archivo .PCM de filtrado para que la herramienta do_brutefir_config.py confeccione el archivo de configuración de brutefir automáticamente. Ejemplo:

    lspk/miAltavoz/44100/lp-hi.pcm 
    lspk/miAltavoz/44100/lp-hi.ini
        [miscel]
        gain =  -9.8 

Esto se refleja en brutefir_config:

    coeff "c_lp-hi1" {
        filename: "/home/firtro/lspk/miAltavoz/44100/lp-hi.pcm";
        format: "FLOAT_LE";
        shared_mem: false;
        attenuation: -9.8;
    };

# Ganancia del PEQ (ecualizador paramétrico)

También debemos verificar la ganacia efectiva de un posible PEQ (eq paramétrico) que vayamos a usar. La ganacia resultante de la suma de varios filtros paramétricos puede exceder la unidad. Ello puede incurrir en **clipping digital** que será arrastrado a la entrada de Brutefir.

Podemos visualizar la curva resultante del ecualizador paramétrico del preset actual con el comando especial **`peq_control.py PEQplot`**.


Se recomienda someter a Ecasound (que es el host del plugin de filtros paramétricos), a un sweep de rango completo de nivel -0.1 dBFS. Es una señal extrema que no ocurrirá nunca pero así nos aseguramos de la ganancia global que debemos ajustar en el PEQ para evitar clipping digital a cualquier frecuencia. Se puede discutir la conveniencia de ruido rosa comos señal de prueba.

Es fácil sintentizar la señal de pruebas por ejemplo con Audacity, guardándola en formato wav. 

_Usuarios avanzados: si nuestro FIRtro tiene escritorio también podemos reproducir directamente con Audacity sobre los puertos de entrada a Ecasound._

Para la prueba:
- Desconectar temporalmente los amplificadores.
- Reproducir la señal de prueba por ejemplo con MPD que la inyectará en los puertos ecasound de JACK.
- Medir posibles clips digitales a la salida de ecasound, con un medidor de peaks para JACK, por ejemplo: 
`ecasignalview -f:f32,2 jack,ecasound null`

Veremos algo así:

    ecasignalview v20051112-10 (2.9.1) -- (C) K.Vehmanen, J.Cunningham
      Input/output: "jack,ecasound" => "null"
      Settings: f32,2 refresh=50ms bsize=128 avg-length=5000ms
    ------------------------------------------------------------------------------
    channel                                 avg-peak      max-peak   clipped
    ------------------------------------------------------------------------------
    Ch-01: ************************          0.62862       0.96344       0
    Ch-02: ************************          0.58096       0.92078       0
    Press spacebar to reset stats

Nota: es ilustrativo ver las conexiones de los puertos de jack con `jack_lsp -c` ó con `qjackctl`, este último requiere X, ver más abajo **Herramientras - Jack**.

Ajustaremos la ganancia global del PEQ en el archivo `lspk/miAltavoz/MiPeq.peq` que corresponda con el preset actual, hasta evitar clipping digital.

El comando  control **`peq_reload`** se encarga de procesar el ajuste realizado en MiPeq.peq.

# Ganancia total

Brutefir es “inmune” a clipping interno entre sus distintas etapas, ya que calcula en coma flotante. El clipping puede ocurrir en la salida, que no debe superar 0 dBFS.

Brutefir dispone de “peak warnings” visualizables en la consola del server de FIRtro, ver más abajo **Herramientas Brutefir**.

Y siguiendo el procedimiento de arriba, también podemos monitorizar la salida de Brutefir, por ejemplo para una configuración de 6 vías:

    ecasignalview -f:f32,6 jack,brutefir null

NOTA: el script **ecasignalview.py** facilita la sintaxis:

    ecasignalview.py brutefir  # monitoriza todas las vías

# Dither

En FIRtro se puede aplicar dither en Brutefir y en Jack, a criterio del usuario. Puede ser deseable aplicar dither en la interfaf de Jack hacia Alsa si el driver de tarjeta requiere reducción de la profundidad de bits (por ejemplo tarjetas usb). Ver la documentación de cada software para ver cómo aplicarlo.
