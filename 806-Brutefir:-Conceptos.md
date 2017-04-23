## Anexo. Brutefir: Conceptos

Para usar FIRtro es necesario familiarizarse con Brutefir ya que es el software principal.

Brutefir es un convolver: a la entrada se conecta un flujo de audio que es procesado con uno o varios FIR y el resultado se entrega en la(s) salida(s).

El archivo `/home/usuario/.brutefir_defaults` fija los valores de funcionamiento por defecto de Brutefir. Son valores 'de fábrica', la mayoría de ellos quedarán sobreescritos por el archivo de configuración de usuario con el que se arrancará el proceso brutefir.

La configuración de usuario de Brutefir queda establecida en un archivo normalmente denominado **`brutefir_config`**, que definirá todos los posibles elementos de funcionamiento de Brutefir. En FIRtro tendremos un archivo `brutefir_config` por cada directorio de filtros de altavoz de determinada Fs de trabajo.

Es un archivo de texto con una esctructura sintáctica que podemos consultar en la [web de Brutefir](https://www.ludd.ltu.se/~torger/brutefir.html#config). A continuación mostramos lo básico.

NOTA: FIRtro dispone de una herramienta para la [generación automatizada](https://github.com/AudioHumLab/FIRtro/wiki/11-Configuración-de-FIRtro-(II)-brutefir_config#generación-automática-de-brutefir_config) del archivo `brutefir_config` adecuado a los filtros existentes en el directorio del altavoz.

## Elementos en Brutefir

Brutefir consta de los siguientes elementos:

### - Ajustes de procesamiento: 

- Fs
- profundidad de bits (32/64)
- longitud y particionado de los filtros
- umbral de dB para powersave
- avisos (run-time warnings).

### - I/O:

- Mapeo de entradas y salidas
- delays
- dither

### - Colección de filtros

La declaración de los sucesivos elementos **`coeff`** simplemente carga en memoria una colección de filtros FIR (que son archivos pcm). Cualquiera de ellos podrá ser aplicado en cada una de las etapas de filtrado `filter`.

### - Estructura de filtrado

- La declaración de las sucesivos elementos **`filter`** en `brutefir_config` nos permite establecer la cadena de filtrado. 

- La atenuación y polaridad aplicada a cada salida (vía) la indicaremos en 'to_outputs:' en los elementos `filter` de salida.

- Al arranque de Brutefir, cada elemento `filter` se cargará con el filtro `coeff` indicado en `brutefir_config`, que podrá ser cambiado al vuelo por otro `coeff` durante el normal funcionamiento del convolver.

## Ejemplo simplificado 1: altavoz de 2 vías:
![basic diagram](https://github.com/AudioHumLab/FIRtro/blob/master/doc/screenshots/brutefir%20basic%202%20way%20diagram.png)

Este esquema se correspondería con el siguiente contenido en un archivo **`brutefir_config`**:


    input "in_L", "in_R" {
            device: "jack" { };
            sample: "AUTO";
            channels: 2/0,1;
    };
    
    output "out_LO_L", "out_LO_R", "out_HI_L", "out_HI_R" {
            device: "jack" { ports:
            "system:playback_1"/"low_L",  "system:playback_2"/"low_R", 
            "system:playback_3"/"high_R", "system:playback_4"/"high_R";
            };
            sample:   "AUTO";
            channels: 4/0,1,2,3;
    };

    coeff "low_LR24_2000Hz" {
            filename:    "/home/firtro/lspk/my2way/44100/low_LR24_2000Hz.pcm";
            format:      "FLOAT_LE";
            attenuation: 0.3;     # ajuste fino para convolución de ganancia unitaria
    };

    coeff "high_LR24_2000Hz" {
            filename:    "/home/firtro/lspk/my2way/44100/high_LR24_2000Hz.pcm";
            format:      "FLOAT_LE";
            attenuation: -1.1;    # ajuste fino para convolución de ganancia unitaria
    };
    
    filter "f_LO_L" {
            from_inputs: "in_L";
            to_outputs:   "out_LO_L"/0.0/1;    # salida aten 0 dB, pol no invertida
            coeff:        "low_LR24_2000Hz";
    };

    filter "f_HI_L" {
            from_inputs: "in_L";
            to_outputs:   "out_HI_L"/6.0/-1;   # salida aten 6 dB, pol invertida
            coeff:        "high_LR24_2000Hz";
    };

    filter "f_LO_R" {
            from_inputs: "in_R";
            to_outputs:   "out_LO_R"/0.0/1;    # salida aten. 0 dB, pol no invertida
            coeff:        "low_LR24_2000Hz";
    };

    filter "f_HI_R" {
            from_inputs: "in_R";
            to_outputs:   "out_HI_R"/6.0/-1;   # salida aten. 6 dB, pol invertida
            coeff:        "high_LR24_2000Hz";
    };

### NOTA: la sección outputs

La sección **`outputs`** define 4 salidas, que en Brutefir quedan referenciadas internamente como:
`"out_LO_L"`  `"out_LO_R"`  `"out_HI_L"`  `"out_HI_R"`

Usamos el módulo de salida hacia **JACK**. El bloque `{ ports: ../.. ../.. ../.. ../.. }` define la correspondencia de conexión con los puertos de Jack y el nombre que tendrán en Jack nuestras salidas de Brutefir:

    Puerto leible                 Puerto escribible
    de Brutefir                   de la tarjeta (system)
    -----------------             ----------------------
    brutefir:low_L       -->--    system:playback_1
    brutefir:low_R       -->--    system:playback_2
    brutefir:high_L      -->--    system:playback_3
    brutefir:high_R      -->--    system:playback_4


## Ejemplo simplificado 2: caja fullrange con ecualización de caja y DRC

![drc + fullrange eq](https://github.com/AudioHumLab/FIRtro/blob/master/doc/screenshots/brutefir%20basic%20drc%20%2B%20fullrange%20diagram.png)

Este esquema se correspondería con el siguiente contenido en un archivo **`brutefir_config`**:

    # --- definición de entradas y salidas ---
    input "in_L", "in_R" {
            device: "jack" { };
            sample: "AUTO";
            channels: 2/0,1;
    };
    output "out_L", "out_R" {
            device: "jack" { ports:
            "system:playback_1"/"out_L",  "system:playback_2"/"out_R" 
            };
            sample:   "AUTO";
            channels: 2/0,1;
    };

    # --- colección de filtros disponibles ---
    coeff "drc_L" {
            filename:    "/home/firtro/lspk/my2way/44100/drc-1/drc_L";
            format:      "FLOAT_LE";
            attenuation: 2.3;     # ajuste fino para convolución de ganancia unitaria
    };
    coeff "drc_R" {
            filename:    "/home/firtro/lspk/my2way/44100/drc-1/drc_R";
            format:      "FLOAT_LE";
            attenuation: 2.3;     # ajuste fino para convolución de ganancia unitaria
    };
    coeff "fr_eq_groupDelay" {
            filename:    "/home/firtro/lspk/my2way/44100/fr_eq_groupDelay.pcm";
            format:      "FLOAT_LE";
            attenuation: -1.1;    # ajuste fino para convolución de ganancia unitaria
    };

    # --- estructura de filtrado ---
    filter "f_DRC_L" {
            from_inputs: "in_L";
            to_filters:  "f_FR_L";
            coeff:       "drc_L";
    };
    filter "f_DRC_R" {
            from_inputs: "in_R";
            to_filters:  "f_FR_R";
            coeff:       "drc_R";
    };
    filter "f_FR_L" {
            from_filters: "f_DRC_L";
            to_outputs:   "out_L";
            coeff:        "fr_eq_groupDelay";
    };
    filter "f_FR_R" {
            from_filters: "f_DRC_R";
            to_outputs:   "out_R";
            coeff:        "fr_eq_groupDelay";
    };
