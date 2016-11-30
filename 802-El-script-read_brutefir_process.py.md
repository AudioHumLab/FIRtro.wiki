## Anexo: información del script “read_brutefir_process.py”

`$ read_brutefir_process.py`
    
    
    --- Outputs map:
    "system:playback_1"/"fr_L"
    "system:playback_2"/"fr_R"
    "system:playback_3"/"hi_L"
    "system:playback_4"/"hi_R"
    "system:playback_7"/"lo_L"
    "system:playback_8"/"lo_R"
    "system:playback_5"/"sw_1"
    
    --- Coeffs available:
                  coeff#: coeff_name:     coeff_pcm_name:
                   0      c_eq0           dirac pulse
                   1      c_eq1           dirac pulse
                   2      c_drc2_L        L RRreq FR_80Hz2nd_emula.pcm
                   3      c_drc2_R        R RRreq FR_80Hz2nd_emula.pcm
                   4      c_drc1_L        L RRreq C5.pcm
                   5      c_drc1_R        R RRreq C5.pcm
                   6      c_drc3_R        R RRreq CD mueble.pcm
                   7      c_drc3_L        L RRreq CD mueble.pcm
                   8      c_drc4_R        R RRreq CD front_1m.pcm
                   9      c_drc4_L        L RRreq CD front_1m.pcm
                  10      c_lp-fr1        lp-fr_oct2_80Hz_2ndOrd_EmulaOriginal.pcm
                  11      c_lp-fr2        lp-fr_oct2_80Hz_3thOrder.pcm
                  12      c_lp-hi3        lp-hi_celestion.pcm
                  13      c_lp-lo4        lp-lo_arp.pcm
                  14      c_lp-sw1        lp-sw_subRELterraza.pcm
                  15      c_mp-fr1        mp-fr_oct2_80Hz_2ndOrd_EmulaOriginal.pcm
                  16      c_mp-fr2        mp-fr_oct2_80Hz_3thOrder.pcm
                  17      c_mp-hi3        mp-hi_celestion.pcm
                  18      c_mp-lo4        mp-lo_arp.pcm
                  19      c_mp-sw1        mp-sw_subRELterraza.pcm
                  20      c_dirac-pulse   dirac pulse
    
    --- Filters Running:
    filter_name:  coeff#: coeff_name:     coeff_pcm_name:
    f_eq_L         0      c_eq0           dirac pulse
    f_eq_R         1      c_eq1           dirac pulse
    f_drc_L       -1      (no filter)     
    f_drc_R       -1      (no filter)     
    f_fr_L        20      c_dirac-pulse   dirac pulse
    f_hi_L        12      c_lp-hi3        lp-hi_celestion.pcm
    f_lo_L        13      c_lp-lo4        lp-lo_arp.pcm
    f_fr_R        20      c_dirac-pulse   dirac pulse
    f_hi_R        12      c_lp-hi3        lp-hi_celestion.pcm
    f_lo_R        13      c_lp-lo4        lp-lo_arp.pcm
    f_sw_1        14      c_lp-sw1        lp-sw_subRELterraza.pcm
    
    --- Jack:
    brutefir:input-0               --<--  ecasound:out_1
    brutefir:input-1               --<--  ecasound:out_2
    brutefir:hi_L                  -->--  system:playback_3
    brutefir:hi_R                  -->--  system:playback_4
    brutefir:lo_L                  -->--  system:playback_7
    brutefir:lo_R                  -->--  system:playback_8
    brutefir:sw_1                  -->--  system:playback_5