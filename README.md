# parlons-app

File di installazione di «Un voyage à Paris» (prima Parlons), un'app Android per imparare il francese. L'app legge `version.json` per trovare le nuove versioni.

`suoni-1.onnx` è il modello che controlla la pronuncia. Si scarica dall'app, solo se lo si vuole. È una versione ridotta a 8 bit di [wav2vec2-french-phonemizer](https://huggingface.co/Cnam-LMSSC/wav2vec2-french-phonemizer) di Cnam-LMSSC, licenza MIT, convertita nel formato ONNX.

## Voci recitate (facoltative)

I file `voce-2-*` sono una **versione modificata** di [Supertonic 3](https://huggingface.co/Supertone/supertonic-3) di Supertone Inc., licenza BigScience Open RAIL-M: la copia completa è in [voce-2-LICENSE.txt](voce-2-LICENSE.txt). Modifiche: i pesi delle quattro reti sono ridotti a 8 bit; `voce-2-timbri.bin` contiene l'elenco dei caratteri e i timbri dei personaggi, ottenuti mescolando quelli originali.

Chi usa o ridistribuisce questi file deve rispettare i limiti d'uso del paragrafo 5 e dell'allegato A della licenza: tra le altre cose, non usarli per ingannare, danneggiare o molestare, né per imitare una persona senza il suo consenso, e dichiarare che il parlato è generato da un computer.

## Opere d'arte

I quadri da comporre nell'app sono dipinti di pubblico dominio (Manet, Monet, Caillebotte, Van Gogh, Delacroix, Seurat, Fragonard, Renoir), da fotografie di [Wikimedia Commons](https://commons.wikimedia.org), ridotti in pixel art.
