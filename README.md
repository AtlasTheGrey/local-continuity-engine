# Local Continuity Engine

Design notes for a local-first generative continuity engine.

Target workstation: dual Xeon E5-2670 (16c/32t), 96 GB DDR3 ECC, XFX RX 570 8 GB.

## Key retrofits

- FFmpeg zoompan native `:fps=24` frame-clock lock (zero micro-stutter).
- Dual-path ComfyUI asset retrieval (disk + HTTP `/view` fallback).
- Automatic master reference clock fallback when inbox is empty.
- Ollama integration for local text stages.

## Status

Public MIT. Implementation notes only. Full pipeline lives in private workstation setup.

## License

MIT
