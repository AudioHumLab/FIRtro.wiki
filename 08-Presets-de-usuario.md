# PRESETS de usuario

Recientemente se ha incorporado a FIRtro presets de usuario, que permiten definir combinaciones de:

- **Vías a activar y coeffs\* de filtrado** que deben cargarse en cada una de las vías.
- **Atenuación y retardo** que debe aplicarse a cada una de las vías.
- **Coeff\* de drc** a usar en el preset, también se admite desactivar la etapa drc.
- **EQ paramétrico** (archivo `xxx.peq`) que se quiere aplicar.
- Ajuste de **balance**.

\* Nota: los coeff de filtrado seleccionables estarán cargados en la memoria de ejecución de Brutefir.

Ejemplos de uso:

- Preconfigurar distintas posiciones de las cajas o del punto de escucha.
- Activar o no el subwoofer cambiando incluso el filtrado.
- Ensayos para pruebas de filtrado de vías, de drc y/o de subwoofer.
- Activar distintos juegos de altavoces con filtrados específicos, con fines experimentales.

## Definición de presets de usuario

Se definen en el archivo **`/home/firtro/lspk/mialtavoz/presets.ini`** (es un archivo de texto de estructura tipo “ini”).

Ver ejemplo en anexos.

## Selección de presets

Se seleccionan mediante un comando

    control preset nombrePreset

O mediante la web:

![Presets Web Page](https://github.com/AudioHumLab/FIRtro/blob/master/doc/screenshots/presets%20web%20page.PNG)