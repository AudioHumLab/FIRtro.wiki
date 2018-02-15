Se dispone del script **`RRreq`** para generar un FIR de DRC a partir de una medida IR (impulso) tomada en el punto de escucha previsto. El formato del archivo del IR puede ser `.wav`, `.pir` (ARTA), `.pcm` (raw float) o `.txt` (raw text values). 

El uso de DSD básicamente consiste en tomar una medida IR en punto de escucha, por ejemplo con ARTA guardamos `L.pir`. Luego lo procesamos en Octave con el script de DSD `RRreq`, y obtendremos un archivo `drc-L.pcm` que podremos cargar en la etapa del convolver Brutefir destinada al efecto.

El usuario podrá afinar el alcance de la ecualización editando el correspondiente archivo `L.req` de parametrización del alcance de la EQ que aplicará el script `RRreq`. 

## Ejemplo de archivo de parametrización DRC de un canal 

**`L.req`**

    %% User Data for RR_req.m octave script

    % FSInputFile Impulse filename, whether .wav, ARTA .pir, 
    %             raw float .pcm or raw text .txt.
    %             These extensions are mandatory for each file type.
    FSInputFile="L.wav";

    % FSFs Sampling frequency of input impulse (not *final* filters)
    % Only applies for raw, not used if FSInputFile is a .wav or .pir file.
    FSFs=48000;

    % GSFs *final* filters
    GSFs=44100;                    
    GSLExp=15;              % usually 2^15 = 32K taps

    % EF Equalization Filter: Reference dB level for magnitude inversion 
    %                         (it depends on measured level)
    EFRef=-2.5;

    % EF Equalization Filter: Avoid equalization of upper range           
    EFBassOnly=false;

    % TW Transition window: Schroeder range
    TWSchroeder=200;        % End of modal range (Hz) (Schroeder freq.?)
    TWIntervalSchroeder=1;  % octaves of progressive elimination of eq.

    % TR Target Response: Bass rolloff
    TRLowXoF=0;             % Target HP Butterworth xover freq
    %                        (use 0 for no crossover)
    TRLowXoOrder=2;         % Target HP Butterworth xover order (usually 2)
    TWFlatInterval=2;       % oct después del xover hasta que se ecualiza plano

    % TR Target Response: Room curves (House_curve, Room_curve, Linkwitz_DSS)
    TRHouseCurve=false;     % Target House Curve.
    TRH_f_corner=500;       % Frecuencia en la que empieza a bajar la curva.
    TRH_atten=6;            % Atenuación a 20kHz.
    TRRoomGain=false;       % Target Room Gain.
    TRR_gain=6;             % Ganancia en DC sobre la respuesta plana.
    TRDSS=false;            % Target Linkwitz DSS curve.

    % TW Transition window: EQ scope and limits
    TWLimitLowF1=20;        % Lím. absoluto de la eq (Low) < TWLimitLowF2
    TWLimitLowF2=40;        % Lím. absoluto eq plano (Low)
    TWLimitHighF1=15000;    % Lím. absoluto eq plano (High)
    TWLimitHighF2=20000;    % Lím. absoluto de la eq (High) > TWLimitHighF1

## Ejecución

    octave:1> RRreq L

… PONER AQUÍ UNA GRAFICA ….
