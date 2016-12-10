# Consideraciones generales

FIRtro puede adaptarse para activar cualquiera de sus etapas de filtrado:

- Etapa de cruce de vías (xover) FIR en Brutefir.
- Etapa de DRC FIR en Brutefir
- Etapa de EQ Paramétrico IIR en Ecasound

La funcionalidad de "Presets de Usuario" facilita cualquier configuración que se desee implementar.

# Los filtros FIR de cruce de vías (xover)

El filtrado de las VÍAS del altavoz (también el filtrado DRC con FIRs) se basa en archivos .pcm localizados las subcarpetas para cada Fs que vayamos a usar, de un directorio dedicado al altavoz:

`/home/firtro/lspk/mialtavoz/44100`

En cada carpeta de Fs también está el archivo **`brutefir_config`** que entre otras cosas define el 'cableado' de cada una de las vías, es decir la correspondencia con las salidas de la tarjeta hacia los amplificadores. **Atención: esto es muy delicado**.
 
# Los filtros FIR de DRC

El filtrado de DRC basado en FIR también se basa en archivos .pcm localizados en subcarpetas.
Ver más adelante **Configuración de FIRtro**.

# Los filtros opcionales IIR (el EQ paramétrico)

Opcionalmente podemos usar el EQ paramétrico, por ejemplo para hacer DRC.

El PEQ corre a acargo de Ecasound, que se controla por un puerto tcp/ip (telnet, netcat).

Para comodidad, el script **`peq_control.py`** es ejecutable desde la línea de comando, admite comandos que se explican más abajo en la sección **Comprobar Ecasound**.

