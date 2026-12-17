# Turok AI Switcher 3.6 Preview

- EN/TR mode also considers RU if installed; unique dictionary-supported layout candidates only. Handles unchanged Latin spelling at word boundaries and Turkish dotted/dotless I. Expanded Turkish vocabulary and context phrases.
- Two-level T9: select a word family, then a complete inflected form; no text insertion before final selection. Reviewed RU/TR/EN families plus conservative dictionary-attested regular suffixes.
- NumPad 1–3 selects either level (Num Lock on); optional top-row digits; mouse and arrow/Tab selection retained. Left/right page through forms.
- Existing preferences and update repository preserved.

101 named Go tests and one installer backup test passed with race detection on Linux. Windows x64 app and installer cross-compiled; archive and hashes verified. Windows GUI behavior and actual Turkish HKL switching are not runtime-tested. Installer unsigned. Morphological coverage is incomplete, not a neural model.

The metadata and checksums are published in this directory. Binary assets still need to be attached to a GitHub pre-release with tag `v3.6.0-preview`; the available integration has no release-asset upload action.
