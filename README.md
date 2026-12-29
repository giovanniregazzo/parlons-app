# parlons-app

File di installazione di Parlons, un'app Android per imparare il francese. L'app legge `version.json` per trovare le nuove versioni.

`suoni-1.onnx` è il modello che controlla la pronuncia. Si scarica dall'app, solo se lo si vuole. È una versione ridotta a 8 bit di [wav2vec2-french-phonemizer](https://huggingface.co/Cnam-LMSSC/wav2vec2-french-phonemizer) di Cnam-LMSSC, licenza MIT, convertita nel formato ONNX.
