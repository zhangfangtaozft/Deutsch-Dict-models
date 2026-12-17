# Deutsch-Dict models

Models the Deutsch-Dict app downloads when a feature first needs them, kept
out of the app to keep its download small. The files are attached to this
repository's releases; the app checks each one against its SHA-256 before
use.

## phonemes-de.onnx — pronunciation scoring

A phoneme recognizer that writes what it hears as eSpeak IPA, every 20 ms.

- Source model: [facebook/wav2vec2-xlsr-53-espeak-cv-ft](https://huggingface.co/facebook/wav2vec2-xlsr-53-espeak-cv-ft)
  (Meta AI; Apache License 2.0). Paper: Xu, Baevski, Auli,
  *Simple and Effective Zero-shot Cross-lingual Phoneme Recognition* (2021).
- Changes: exported to ONNX (input `input_values` [1, samples] at 16 kHz,
  normalized; output `logits` [1, frames, 392]) and its matrix
  multiplications quantized to 4 bits (ONNX Runtime MatMulNBits, block 128,
  symmetric). On test recordings the quantized model picks the same symbol
  as the original in every frame.
- Size: 213124226 bytes (213 MB).
- Releases are tagged `phonemes-de-` and the first 12 hex digits of the
  file's SHA-256.

## Licence

The models here are distributed under the Apache License 2.0 (see
[LICENSE](LICENSE)), as their sources are. This modified version is
provided as is, without warranties.
