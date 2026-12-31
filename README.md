# parlons-app

File di installazione di «Un voyage à Paris» (prima Parlons), un'app Android per imparare il francese. L'app legge `version.json` per trovare le nuove versioni.

`suoni-1.onnx` è il modello che controlla la pronuncia. Si scarica dall'app, solo se lo si vuole. È una versione ridotta a 8 bit di [wav2vec2-french-phonemizer](https://huggingface.co/Cnam-LMSSC/wav2vec2-french-phonemizer) di Cnam-LMSSC, licenza MIT, convertita nel formato ONNX.

## Voci recitate (facoltative)

I file `voce-1-*.onnx` sono il modello francese di [Pocket TTS](https://github.com/kyutai-labs/pocket-tts) di Kyutai, licenza [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), nella versione ONNX a 8 bit di [btxev3](https://huggingface.co/btxev3/pocket-tts-onnx), non modificata. `voce-1-timbri.bin` contiene i timbri dei personaggi: sono voci inventate, non di persone vere.
