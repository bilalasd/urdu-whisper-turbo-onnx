# Urdu Whisper turbo, ONNX int8 for sherpa-onnx

A phone-ready copy of [umairmukati/urdu-whisper-turbo](https://huggingface.co/umairmukati/urdu-whisper-turbo)
(revision `ece8c4584a97390e737898af264a4385978d1564`), a fine-tune of OpenAI Whisper large-v3-turbo for Urdu.
It transcribes English, Urdu and mixed speech.

## Files (in the release)

| File | Bytes | SHA-256 |
|---|---|---|
| `urdu-encoder.int8.onnx` | 674622347 | `9abea5a7d447aabe738876233df47a0c295e123cd18a2c25864ac0b99ef8e7fa` |
| `urdu-decoder.int8.onnx` | 361070805 | `3fb10b64228c3e12488c43536fea2e1cc09b5cd697dd829db04c23efefb91f3e` |

Use them with the standard Whisper multilingual `tokens.txt` from sherpa-onnx (same as `base-tokens.txt`).

## How it was made

1. The Hugging Face weights were renamed to the original OpenAI Whisper layout.
2. They were exported with sherpa-onnx `scripts/whisper/export-onnx.py --model turbo`.
3. MatMul weights were quantized to int8.

No weights were retrained or changed beyond that conversion.

## Licence and credit

CC BY-SA 4.0, the licence of the original model.

- Model: Urdu Whisper turbo by umairmukati.
- Based on: Whisper by OpenAI.
- Changes: converted to ONNX and quantized to int8, as above.
