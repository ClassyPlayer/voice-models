# Voice models

Speech models for Voice Search in [Classy](https://github.com/ClassyPlayer/Classy), the music player for the Innioasis Y1 and Y2. The model files are in the [releases](https://github.com/ClassyPlayer/voice-models/releases), one release for each model.

## Models

### `moonshine-tiny-en-2026-02-27`

Moonshine tiny, English, quantized (44 MB).

| File | Bytes | SHA-256 |
|---|---|---|
| [`encoder_model.ort`](https://github.com/ClassyPlayer/voice-models/releases/download/moonshine-tiny-en-2026-02-27/encoder_model.ort) | 13281600 | `94e90a4654fc45cdfedb77c4c08e1739f48862998e58fada384b25118134f221` |
| [`decoder_model_merged.ort`](https://github.com/ClassyPlayer/voice-models/releases/download/moonshine-tiny-en-2026-02-27/decoder_model_merged.ort) | 30412256 | `cf524c4862d36e9e5ab032eddc73637efd822d70e868ac575cf1a46e1e4708a0` |
| [`tokens.txt`](https://github.com/ClassyPlayer/voice-models/releases/download/moonshine-tiny-en-2026-02-27/tokens.txt) | 549350 | `2870d843e14c1e187bf1913a521562a63b53933814bd7f2145120468f494a049` |

Source: unchanged files from [`sherpa-onnx-moonshine-tiny-en-quantized-2026-02-27.tar.bz2`](https://github.com/k2-fsa/sherpa-onnx/releases/download/asr-models/sherpa-onnx-moonshine-tiny-en-quantized-2026-02-27.tar.bz2) of [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx). The model is by [Moonshine AI](https://github.com/moonshine-ai/moonshine).

## Install by hand

1. Download the three files of the model.
2. Copy them to a folder named `Voice` at the top of the internal storage or the SD card of the player.
3. On the player, turn on Voice Search in Settings.

## Rules for releases

- Do not replace or remove the files of a published release: apps can use their exact addresses and checksums.
- A new model, or a new version of a model, gets a new release with a new tag.
- Check the licence of each model before you add it.

## Licence

The English Moonshine models have the [MIT License](LICENSE), copyright Useful Sensors, Inc. (dba Moonshine AI). Each release has the original licence file of its model. The Moonshine models for other languages have a different licence and are not here.
