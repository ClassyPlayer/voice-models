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

### `zipa-small-crctc-int8-2026-02-12`

ZIPA small, int8 (70 MB). It hears the sounds of any language and writes them in IPA. In Classy, its name is *Any Language (Beta)*.

| File | Bytes | SHA-256 |
|---|---|---|
| [`model.int8.onnx`](https://github.com/ClassyPlayer/voice-models/releases/download/zipa-small-crctc-int8-2026-02-12/model.int8.onnx) | 70677867 | `d22fa851fccab37d19dd04f3adf40bbccd984cba66efffbe1d29c431ce24e61a` |
| [`tokens.txt`](https://github.com/ClassyPlayer/voice-models/releases/download/zipa-small-crctc-int8-2026-02-12/tokens.txt) | 769 | `f8e042a0c9130532b22d03ec7cae2f75a23fbec70c450c31a8efb51787b2b8fe` |

Source: unchanged files from [`sherpa-onnx-zipa-small-crctc-multi-lang-int8-2026-02-12.tar.bz2`](https://github.com/k2-fsa/sherpa-onnx/releases/download/asr-models/sherpa-onnx-zipa-small-crctc-multi-lang-int8-2026-02-12.tar.bz2) of [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx). The model is [ZIPA](https://github.com/lingjzhu/zipa) by Zhu, Samir, Chodroff and Mortensen.

## Dictionaries

### `name-readings-2026-12-16`

How names with Chinese characters are said, for *Settings → Voice Search → Name Readings*. They are not speech models: they work together with ZIPA.

| File | Bytes | SHA-256 |
|---|---|---|
| [`ja.tsv.gz`](https://github.com/ClassyPlayer/voice-models/releases/download/name-readings-2026-12-16/ja.tsv.gz) (Japanese) | 3324568 | `d3a51d21010ec47ef3405693527daee9f5e4c3e79fded8f3aef5962d515a284c` |
| [`zh.tsv.gz`](https://github.com/ClassyPlayer/voice-models/releases/download/name-readings-2026-12-16/zh.tsv.gz) (Chinese) | 151951 | `dc7ad292674a067a59a0166f33d312c629596b23ccdbb28abc3bdde06584b92a` |

Source: made with [`build_readings.py`](https://github.com/ClassyPlayer/Classy/blob/main/tools/voice_search/build_readings.py). `ja.tsv.gz` is from ENAMDICT, JMdict and KANJIDIC2 of the [Electronic Dictionary Research and Development Group](https://www.edrdg.org/). `zh.tsv.gz` is from [pinyin-data](https://github.com/mozillazg/pinyin-data) and [phrase-pinyin-data](https://github.com/mozillazg/phrase-pinyin-data).

## Install by hand

1. Download the files of one model (from its table). The dictionaries cannot be installed by hand.
2. Copy them to a folder named `Voice` at the top of the internal storage or the SD card of the player.
3. On the player, turn on Voice Search in Settings.

## Rules for releases

- Do not replace or remove the files of a published release: apps can use their exact addresses and checksums.
- A new model, or a new version of a model, gets a new release with a new tag.
- Check the licence of each model before you add it.

## Licence

The English Moonshine models have the [MIT License](LICENSE), copyright Useful Sensors, Inc. (dba Moonshine AI). ZIPA has the [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) licence. The Japanese dictionary is the property of the Electronic Dictionary Research and Development Group and is used in conformance with the Group's [licence](https://www.edrdg.org/edrdg/licence.html) ([CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)); the Chinese one is from data with the MIT License. Each release has the licence of its files. The Moonshine models for other languages have a different licence and are not here.
