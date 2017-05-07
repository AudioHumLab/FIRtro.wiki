## Anexo: archivos de configuración del EQ paramétrico.

El ecualizador paramétrico se configura en archivos `xxxx.peq`. Son archivos de texto con estructura “.ini”, en la carpeta del altavoz, ejemplo:
    
    #    Active:     Frec:  BW(oct):   Gain:
    
    [left]
    global1  = 1                        -4.5
    f1       = 1      54.4    0.1442    -5.7
    f2       = 1       161    0.1442    -8.6
    f3       = 1       260    0.1442   -13.2
    f4       = 1       296    0.7140     8.2
    global2  = 1                         0.0
    f5       = 1       419    0.2287    -8.2
    f6       = 1      1090    0.4490    -2.2
    f7       = 1      3310    1.0097     2.2
    f8       = 1      7320    0.5732     2.8
    global3  = 1                         0.0
    f9       = 0        10    1.0        0.0
    f10      = 0        10    1.0        0.0
    f11      = 0        10    1.0        0.0
    f12      = 0        10    1.0        0.0
    
    [right]
    global1  = 1                        -4.5
    f1       = 1      54.4    0.1442   -10.2
    f2       = 1      87.7    0.1442    -8.6
    f3       = 1       303    0.1442     9.0
    f4       = 1       330    0.1442    -7.7
    global2  = 1                         0.0
    f5       = 1       419    0.1442    -4.5
    f6       = 1       607    0.2287     3.3
    f7       = 1      3110    1.0840     2.2
    f8       = 1      7470    0.6502     2.6
    global3  = 1                         0.0
    f9       = 0        10    1.0        0.0
    f10      = 0        10    1.0        0.0
    f11      = 0        10    1.0        0.0
    f12      = 0        10    1.0        0.0
    
## Anexo: visualización de ajustes del EQ paramétrico.

Podemos consultar los ajustes en curso con el comando especial PEQdump:
    
`peq_control.py PEQdump`
    
    #   Active     Freq     BW    Gain
    
    [left]
    global1 =  1                    0.00
    f1  =      1    47.40   0.08   -6.20
    f2  =      1    50.60   0.19    4.00
    f3  =      1    56.20   0.10   -9.90
    f4  =      1   100.00   0.13   -4.60
    global2 =  1                    0.00
    f5  =      1   144.00   0.13   -6.60
    f6  =      1   173.00   0.07   -4.70
    f7  =      1   215.00   0.29   -3.50
    f8  =      1   263.00   0.29   -1.70
    global3 =  1                    0.00
    f9  =      1   301.00   0.29    3.10
    f10 =      1   534.00   0.48   -4.00
    f11 =      0    10.00   1.00    0.00
    f12 =      0    10.00   1.00    0.00
    
    [right]
    global1 =  1                    0.00
    f1  =      1    56.60   0.16  -14.40
    f2  =      1    88.20   0.17   -6.00
    f3  =      1   100.00   0.16   -4.40
    f4  =      1   129.00   0.03   -5.60
    global2 =  1                    0.00
    f5  =      1   144.00   0.05   -4.90
    f6  =      1   174.00   0.06   -7.10
    f7  =      1   253.00   0.29   -4.30
    f8  =      1   272.00   0.29    4.00
    global3 =  1                    0.00
    f9  =      1   323.00   0.29   -3.80
    f10 =      1   574.00   0.85   -4.20
    f11 =      1  1356.00   0.29   -2.80
    f12 =      0    10.00   1.00    0.00
    
## Anexo: gráficas del EQ paramétrico.

Podemos visualizar las curvas aplicadas en curso:
* Visualizando la página DRC de la web de FIRtro
* Desde un terminal con el comando especial PEQplot:

    peq_control.py PEQplot

![PEQ](https://github.com/AudioHumLab/FIRtro/blob/master/doc/screenshots/peq.png)

