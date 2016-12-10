## Anexo. Brutefir: Conceptos

Para usar FIRtro es necesario familiarizarse con Brutefir ya que es el software principal.

Brutefir es un convolver: a la entrada se conecta un flujo de audio que es procesado con uno o varios FIR y el resultados se entraga en la(s) salida(s).

El funcionamiento de Brutefir queda establecido en un archivo normalmente denominado **`brutefir_config`**, que definirá todos los posibles elementos de funcionamiento de Brutefir.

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

- La declaración de las sucesivos elementos **`filter`** en brutefir_config es la que nos permite establecer la cadena de filtrado. 

- La atenuación y polaridad aplicada a cada salida (vía) se indica en la 'output:' de cada elemento `filter`.

## Ejemplo simplificado:
![basic diagram](https://github.com/AudioHumLab/FIRtro/blob/master/doc/screenshots/brutefir%20basic%20example%20diagram.png)

Este esquema se correspondería con el siguiente contenido en un archivo brutefir_config:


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
            shared_mem:  false;
            attenuation: 0.3;     # ajuste para que la convolución resulte con ganancia unitaria
    };

    coeff "high_LR24_2000Hz" {
            filename:    "/home/firtro/lspk/my2way/44100/high_LR24_2000Hz.pcm";
            format:      "FLOAT_LE";
            shared_mem:  false;
            attenuation: -1.1;    # ajuste para que la convolución resulte con ganancia unitaria
    };
    
    filter "f_LO_L" {
            from_inputs: "in_L";
            to_outputs:   "out_LO_L"/0.0/1;    # salida con aten 0 dB y polaridad no invertida
            coeff:        "low_LR24_2000Hz";
    };

    filter "f_HI_L" {
            from_inputs: "in_L";
            to_outputs:   "out_HI_L"/6.0/-1;   # salida con aten 6 dB y polaridad invertida
            coeff:        "high_LR24_2000Hz";
    };

    filter "f_LO_R" {
            from_inputs: "in_R";
            to_outputs:   "out_LO_R"/0.0/1;    # salida con aten 0 dB y polaridad no invertida
            coeff:        "low_LR24_2000Hz";
    };

    filter "f_HI_R" {
            from_inputs: "in_R";
            to_outputs:   "out_HI_R"/6.0/-1;   # salida con aten 6 dB y polaridad invertida
            coeff:        "high_LR24_2000Hz";
    };
