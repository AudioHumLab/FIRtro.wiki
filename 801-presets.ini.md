## Anexo. Ejemplo de archivo ~/lspk/mialtavoz/presets.ini

`cat lspk/c5+cd+rel/presets.ini `
    
    ; Sintaxis:
    ;
    ; [preset_name]  nombre descriptivo
    ;
    ; --- Opción multivía:
    ; lo|mi|hi  = attenuation**  delay**  pcm_name*
    ; (idem para mi y hi)
    ;
    ; --- Opción full range:
    ; fr        = attenuation**  delay**  pcm_name*
    ;
    ; --- Opción subwoofer:
    ; sw        = attenuation**  delay**  pcm_name*
    ;
    ;             *   sin el prefijo de la fase ni la extensión
    ;                 en vías fr se admite "dirac_pulse" para no filtrar la vía
    ;             **  valores trasladados a la salida del filter de brutefir
    ;
    ; --- Ecualizador paramétrico PEQ
    ; peq       = nombre del archivo .peq (sin la extensión)
    ;             off
    ;
    ; --- Filtrado DRC:
    ; drc       = pcm_name sin el prefijo del canal ni la extensión
    ;             off
    ;
    
    [c5]
    ; (i) nótese que aquí no hay SUBWOOFER
    fr          = 0.0   0.0     dirac_pulse
    peq         = c5
    drc         = off
    balance     = 0
    
    [c5+sub]
    fr          = 0.0   0.0     fr_oct2_80Hz_3thOrder 
    sw          = 0.0   0.0     sw_subRELterraza
    peq         = c5
    ;drc         = RRreq C5
    drc         = off
    balance     = 0
    
    [cd+sub(mueble)]
    lo          = 9.0   0.0     lo_arp
    hi          = 9.0   0.0     hi_celestion
    ;sw          = 7.0   7.3     sw_subRELterraza
    sw          = 5.0   7.3     sw_subRELterraza
    peq         = cd+sub(mueble)
    ;peq         = off
    ;drc         = RRreq CD mueble
    drc         = off
    balance     = 0
    
    [cd+sub(front_1m)]
    lo          = 9.0   0.0     lo_arp
    hi          = 9.0   0.0     hi_celestion
    sw          = 7.0   7.3     sw_subRELterraza
    ;peq         = CD+sub(front_1m)
    peq         = off
    drc         = RRreq CD front_1m
    ;drc         = off
    balance     = 0