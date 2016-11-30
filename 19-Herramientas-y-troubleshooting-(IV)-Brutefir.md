# Brutefir, convolución, conceptos.

Brutefir es un convolver. Toma una señal de entrada y la procesa haciendo convoluciones, la salida puede resultar en varias señales, por ejemplo graves, medios y agudos.

Es totalmente abierto a configurar las etapas de convolución que necesitemos, tanto en serie (para EQs globales) como en paralelo (para cortes de vías).

En un convolver concurrente (multivía), la característica más relevante es la longitud de los filtros FIR .pcm. A mayor longitud, mayor resolución en graves pero mayor esfuero de %CPU.

Ajustaremos Brutefir a la capacidad de nuestra máquina:

- **Brutefir es el proceso que más carga la CPU del sistema**. 
- Deberemos experimentar con las longitudes de los filtros y el consumo de CPU (real time index “rti”). Un punto de partida son longitudes de 32K taps.
- Brutefir permite el particionado de la convolución. Es una mejora del algoritmo interno que se traduce en una menor latencia de procesamiento entre la entrada y la salida de una muestra de señal. Esto es a costa de un mayor esfuerzo %CPU.
Cabe señalar que el uso de FIR de lp (lineal phase) introduce un rertardo ineludible en la señal debido a la correción temporal (de fase) que implementa. Este retardo no es causado por la CPU, es por la propia naturaleza de un filtro de fase lineal. Por contra un FIR de mp (minimum phase) no introduce retardo (solo la latencia del procesamiento). Tampoco introduce retardo un IIR, salvo la mínima latencia del cálculo DSP.

## Las entidades principales en Brutefir son:

- **I/O Modules**. Usaremos su módulo JACK para definir una entrada y tantas salidas como necesitemos para nuestro altavoz multivía.
- **Coeffs**. Brutefir puede cargar un banco de coeffients en formato .pcm que podrán ser aplicados en las etapas de filtrado (convolución).
- **Filters**. Definen el mapa de routing del audio: desde dónde (from:) y hacia dónde (to:) aplicamos un coeff en convolución con la señal, para en definitiva filtrarla.
- **Logic Modules**. Dispone de módulos multipropósito:
    - **cli** (Command Line Interface) es el módulo que permite interactuar al vuelo con Brutefir (tcp/ip telnet)
    - **eq** (run-time equalizer) es un módulo que ofrece la funcionalidad de un EQ tradicional, pero controlable en amplitud y fase y con tantos “slider” como queramos. FIRtro lo usa para “dibujar” las curvas de tonos, de EQ de sala y de compensación loudness iso 226:2003.

Se recomienda familiarizarse con un archivo `brutefir_config` de FIRtro. Ver ejemplo anexo.

Ver más en http://www.ludd.luth.se/~torger/brutefir.html

# Comprobar Brutefir

El script de FIRtro `tb` nos conecta con Brutefir (telnet) y podremos comprobar (y cambiar con precaución) su configuración al vuelo:

    $ tb
    Trying 127.0.0.1...
    Connected to localhost.
    Escape character is '^]'.
    
    Welcome to BruteFIR, type "help" for help.
    
    > help
    Commands:
    
    lf -- list filters.
    lc -- list coeffient sets.
    li -- list inputs.
    lo -- list outputs.
    lm -- list modules.
    
    cfoa -- change filter output attenuation.
            cfoa <filter> <output> <attenuation|Mmultiplier>
    cfia -- change filter input attenuation.
            cfia <filter> <input> <attenuation|Mmultiplier>
    cffa -- change filter filter-input attenuation.
            cffa <filter> <filter-input> <attenuation|Mmultiplier>
    cfc  -- change filter coefficients.
            cfc <filter> <coeff>
    cfd  -- change filter delay. (may truncate coeffs!)
            cfd <filter> <delay blocks>
    cod  -- change output delay.
            cod <output> <delay> [<subdelay>]
    cid  -- change input delay.
            cid <input> <delay> [<subdelay>]
    tmo  -- toggle mute output.
            tmo <output>
    tmi  -- toggle mute input.
            tmi <input>
    imc  -- issue input module command.
            imc <index> <command>
    omc  -- issue output module command.
            omc <index> <command>
    lmc  -- issue logic module command.
            lmc <module> <command>
    
    sleep -- sleep for the given number of seconds [and ms], or blocks.
             sleep 10 (sleep 10 seconds).
             sleep b10 (sleep 10 blocks).
             sleep 0 300 (sleep 300 milliseconds).
    abort -- terminate immediately.
    tp    -- toggle prompt.
    ppk   -- print peak info, channels/samples/max dB.
    rpk   -- reset peak meters.
    upk   -- toggle print peak info on changes.
    rti   -- print current realtime index.
    quit  -- close connection.
    help  -- print this text.
    
    Notes:
    
    - When entering several commands on a single line,
      separate them with semicolons (;).
    - Inputs/outputs/filters can be given as index
      numbers or as strings between quotes ("").

El comando `rti` del CLI de Brutefir muestra el **real time index**, que equivale al consumo de recursos de **CPU**.

Es conveniente revisar los filtros cargados antes de encender los amplificadores, para ello podemos leer la sección `filters running` que muestra el script **`read_brutefir_process.py`** (ver anexo). Este script también muestra el **mapeo de vías y las conexiones actuales desde Brutefir a la tarjeta de sonido**.

Los comandos `lc` y `lf` del CLI de Brutefir muestran información detallada de la polaridad y de la atenuación aplicada en cada etapa de filtrado (salidas).

El comando `lo` del CLI de Brutefir muestra los retardos en samples, en cada salida.

La polaridad y la atenuación de las etapas de filtrado de vía y los retardos en las salidas se pueden configurar en un archivo `custom/brutefir_xxx.ini` para generar automáticamente un archivo `brutefir_config`.
