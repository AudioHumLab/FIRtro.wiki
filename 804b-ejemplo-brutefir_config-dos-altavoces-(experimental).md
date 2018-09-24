# Anexo: ejemplo dos altavoces (experimental)

En este caso disponemos de una tarjeta de 8 canales y dos juegos de altavoces más un subwoofer que podremos activar gracias a las oportunas definiciones en un archivo `presets.ini` (presets de usuario).

NOTA: en esta aplicación, toda la configuración residirá en un único directorio de "altavoz" con la particularidad de haber realmente dos juegos de altavoces:

- Un altavoz "full range" está conectado a dos puertos de salida. 
- Otro altavoz de dos vías está conectado a cuatro puertos.
- Dos subwoofers van conectados sendos puertos.

Esta es una configuración experimental. Por ejemplo, el subwoofer puede ser compartido con uno u otro altavoz, con distintos filtros o delays, o puede ser desactivado, simplemente eligiendo el preset oportuno.

También se usa un filtrado diferenciado para la via 'hi' de tweeters en cada canal.

    # --------------------------------------------------
    #    GENERADO POR do_brutefir_config.py BASADO EN:
    #    /home/firtro/lspk/c5+dipojornos/brutefir_config.ini
    # --------------------------------------------------

    # ------------------------------
    # ------ GENERAL SETTINGS ------
    # ------------------------------

    sampling_rate:     44100;

    filter_length:     4096,8;
    float_bits:        32;

    overflow_warnings: true;
    allow_poll_mode:   false;
    monitor_rate:      true;
    powersave:         -80;
    lock_memory:       true;
    show_progress:     false;

    # -------------------------
    # --------  I/O -----------
    # -------------------------

    input "in_L", "in_R" {
        # Sin conexiones a priori en la entrada:
        device: "jack" { };
        sample: "AUTO";
        channels: 2/0,1;
    };

    output "fr_L", "fr_R", "hi_L", "hi_R", "lo_L", "lo_R", "sw_amr", "sw_rel" {
        # mapeo de las 8 salidas:
        device: "jack" { ports:
        "system:playback_1"/"fr_L", "system:playback_2"/"fr_R",
        "system:playback_3"/"hi_L", "system:playback_4"/"hi_R",
        "system:playback_7"/"lo_L", "system:playback_8"/"lo_R",
        "system:playback_5"/"sw_amr", "system:playback_6"/"sw_rel";
        };
        sample:   "AUTO";
        channels: 8/0,1,2,3,4,5,6,7;
        maxdelay: 1000;
        dither:   true;
        delay:    0,0,0,0,0,0,0,321; # 'samples' that are equivalent in 'ms' to 0,0,0,0,0.0,0.0,0.0,7.3
    };

    # --------------------------------
    # ----- EQ & LOUDNESS COEFFs -----
    # --------------------------------

    coeff "c_eq0" {
        filename: "dirac pulse";
        shared_mem: true;
        blocks: 1; # suficiente para hacer curvas de EQ suave
    };
    coeff "c_eq1" {
        filename: "dirac pulse";
        shared_mem: true;
        blocks: 1; # suficiente para hacer curvas de EQ suave
    };

    # --------------------------------
    # ---------- DRC COEFFs ----------
    # --------------------------------

    coeff "c_drc4_L" {
        filename:    "/home/firtro/lspk/c5+dipojornos/44100/drc-4-L RRreq CD front_1m.pcm";
        format:      "FLOAT_LE";  shared_mem:  false;
        attenuation: 0.0;
    };
    coeff "c_drc4_R" {
        filename:    "/home/firtro/lspk/c5+dipojornos/44100/drc-4-R RRreq CD front_1m.pcm";
        format:      "FLOAT_LE";  shared_mem:  false;
        attenuation: 0.0;
    };
    coeff "c_drc3_R" {
        filename:    "/home/firtro/lspk/c5+dipojornos/44100/drc-3-R RRreq CD mueble.pcm";
        format:      "FLOAT_LE";  shared_mem:  false;
        attenuation: 0.0;
    };
    coeff "c_drc3_L" {
        filename:    "/home/firtro/lspk/c5+dipojornos/44100/drc-3-L RRreq CD mueble.pcm";
        format:      "FLOAT_LE";  shared_mem:  false;
        attenuation: 0.0;
    };
    coeff "c_drc2_L" {
        filename:    "/home/firtro/lspk/c5+dipojornos/44100/drc-2-L lp-rew.pcm";
        format:      "FLOAT_LE";  shared_mem:  false;
        attenuation: 0.0;
    };
    coeff "c_drc2_R" {
        filename:    "/home/firtro/lspk/c5+dipojornos/44100/drc-2-R lp-rew.pcm";
        format:      "FLOAT_LE";  shared_mem:  false;
        attenuation: 0.0;
    };
    coeff "c_drc1_L" {
        filename:    "/home/firtro/lspk/c5+dipojornos/44100/drc-1-L mp-rew.pcm";
        format:      "FLOAT_LE";  shared_mem:  false;
        attenuation: 0.0;
    };
    coeff "c_drc1_R" {
        filename:    "/home/firtro/lspk/c5+dipojornos/44100/drc-1-R mp-rew.pcm";
        format:      "FLOAT_LE";  shared_mem:  false;
        attenuation: 0.0;
    };

    # --------------------------------
    # ---------- XO COEFFs -----------
    # --------------------------------

    coeff "c_lp-hi_0" {
        filename:    "/home/firtro/lspk/c5+dipojornos/44100/lp-hi-L.pcm";
        format:      "FLOAT_LE";  shared_mem:  false;
        attenuation: -15.8;
    };
    coeff "c_mp-hi_0" {
        filename:    "/home/firtro/lspk/c5+dipojornos/44100/mp-hi-L.pcm";
        format:      "FLOAT_LE";  shared_mem:  false;
        attenuation: -15.8;
    };

    coeff "c_lp-hi_1" {
        filename:    "/home/firtro/lspk/c5+dipojornos/44100/lp-hi-R.pcm";
        format:      "FLOAT_LE";  shared_mem:  false;
        attenuation: -15.8;
    };
    coeff "c_mp-hi_1" {
        filename:    "/home/firtro/lspk/c5+dipojornos/44100/mp-hi-R.pcm";
        format:      "FLOAT_LE";  shared_mem:  false;
        attenuation: -15.8;
    };

    coeff "c_lp-hi_2" {
        filename:    "/home/firtro/lspk/c5+dipojornos/44100/lp-hi.pcm";
        format:      "FLOAT_LE";  shared_mem:  false;
        attenuation: -15.8;
    };
    coeff "c_mp-hi_2" {
        filename:    "/home/firtro/lspk/c5+dipojornos/44100/mp-hi.pcm";
        format:      "FLOAT_LE";  shared_mem:  false;
        attenuation: -15.8;
    };

    coeff "c_lp-lo_0" {
        filename:    "/home/firtro/lspk/c5+dipojornos/44100/lp-lo.pcm";
        format:      "FLOAT_LE";  shared_mem:  false;
        attenuation: -22.63;
    };
    coeff "c_mp-lo_0" {
        filename:    "/home/firtro/lspk/c5+dipojornos/44100/mp-lo.pcm";
        format:      "FLOAT_LE";  shared_mem:  false;
        attenuation: -22.63;
    };

    coeff "c_lp-sw_0" {
        filename:    "/home/firtro/lspk/c5+dipojornos/44100/lp-sw-amr_60Hz.pcm";
        format:      "FLOAT_LE";  shared_mem:  false;
        attenuation: -00.00;
    };
    coeff "c_mp-sw_0" {
        filename:    "/home/firtro/lspk/c5+dipojornos/44100/mp-sw-amr_60Hz.pcm";
        format:      "FLOAT_LE";  shared_mem:  false;
        attenuation: -00.00;
    };

    coeff "c_lp-sw_1" {
        filename:    "/home/firtro/lspk/c5+dipojornos/44100/lp-sw-rel.pcm";
        format:      "FLOAT_LE";  shared_mem:  false;
        attenuation: -00.00;
    };
    coeff "c_mp-sw_1" {
        filename:    "/home/firtro/lspk/c5+dipojornos/44100/mp-sw-rel.pcm";
        format:      "FLOAT_LE";  shared_mem:  false;
        attenuation: -00.00;
    };

    # coeficiente comodín para vias full range sin filtrado
    coeff "c_dirac-pulse" {
        filename:    "dirac pulse";
        format:      "FLOAT_LE";  shared_mem:  false;
        attenuation: 0.0;
    };

    # ------------------------------
    # --------  CONVOLVER   --------
    # ------------------------------

    # --- EQ filtering:

    filter "f_eq_L" {
        from_inputs:  "in_L";
        to_filters:   "f_drc_L", "f_drc_R" ;
        coeff:        "c_eq0";
    };
    filter "f_eq_R" {
        from_inputs:  "in_R";
        to_filters:   "f_drc_L", "f_drc_R" ;
        coeff:        "c_eq1";
    };

    # --- DRC filtering (se reciben los dos canales para poder hacer MONO):

    filter "f_drc_L" {
        from_filters: "f_eq_L"//1, "f_eq_R"//0 ;
        to_filters:   "f_fr_L", "f_hi_L", "f_lo_L", "f_sw_amr", "f_sw_rel";
        coeff:        -1;
    };
    filter "f_drc_R" {
        from_filters: "f_eq_L"//0, "f_eq_R"//1 ;
        to_filters:   "f_fr_R", "f_hi_R", "f_lo_R", "f_sw_amr", "f_sw_rel";
        coeff:        -1;
    };

    # --- XOVER filtering:

    filter "f_fr_L" {
        from_filters: "f_drc_L";
        to_outputs:   "fr_L"/0.0/1;
        coeff:        -1;
    };
    filter "f_hi_L" {
        from_filters: "f_drc_L";
        to_outputs:   "hi_L"/14.0/-1;
        coeff:        "c_lp-hi_0";
    };
    filter "f_lo_L" {
        from_filters: "f_drc_L";
        to_outputs:   "lo_L"/14.0/1;
        coeff:        "c_lp-lo_0";
    };
    filter "f_fr_R" {
        from_filters: "f_drc_R";
        to_outputs:   "fr_R"/0.0/1;
        coeff:        -1;
    };
    filter "f_hi_R" {
        from_filters: "f_drc_R";
        to_outputs:   "hi_R"/14.0/-1;
        coeff:        "c_lp-hi_1";
    };
    filter "f_lo_R" {
        from_filters: "f_drc_R";
        to_outputs:   "lo_R"/14.0/1;
        coeff:        "c_lp-lo_0";
    };

    # --- SUB filtering:

    filter "f_sw_amr" {
        from_filters: "f_drc_L"/3.0, "f_drc_R"/3.0;
        to_outputs:   "sw_amr"/12.0/1;
        coeff:        "c_lp-sw_0";
    };
    filter "f_sw_rel" {
        from_filters: "f_drc_L"/3.0, "f_drc_R"/3.0;
        to_outputs:   "sw_rel"/6.5/1;
        coeff:        "c_lp-sw_1";
    };
