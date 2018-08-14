Para que FIRtro funcione con alguno de los posibles altavoces que tengamos en **`~/lspk/altavozX`** se precisa:

- Ajustar `loudspeaker = altavozX` en **`audio/config`**
- Ajustar valores válidos de `drc`, `peq` y `preset` en **`audio/status`** (peq y preset pueden estar vacíos)
- Y relanzar FIRtro con el comando **`initfirtro.py`** 

Para comodidad y uso por ejemplo con un botón de la web de control, se proporcionan dos scripts:

[lspk_change.sh](https://github.com/AudioHumLab/FIRtro/blob/master/bin_custom.example/lspk_change.sh)

[lspk_rotate.sh](https://github.com/AudioHumLab/FIRtro/blob/master/bin_custom.example/lspk_rotate.sh)
