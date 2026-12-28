# Local Continuity Engine

Design notes and atomic patterns for a local-first generative continuity engine. Built for people running long-form image/video pipelines (ComfyUI, FFmpeg, local LLMs) on modest hardware who need deterministic frame timing, reliable asset retrieval, and uninterrupted muxing without cloud dependencies.

## Target workstation (locked example)

- GPU: XFX AMD Radeon RX 570 (8192 MB GDDR5, Polaris gfx803, 224 GB/s, PCIe 3.0 x16)
- CPU: Dual Intel Xeon E5-2670 (16 cores / 32 threads @ 2.60 GHz)
- RAM: 96 GB DDR3 ECC
- OS: Windows 10 Professional 64-bit (22H2)

## Key retrofits that solve real friction

1. **FFmpeg zoompan native `:fps=24` frame-clock lock**  
   Injects `:fps=24` directly inside the zoompan filter graph so output is exact integer frames with 0.0 ms drift. Camera motion tags map to deterministic trajectories. Critical for multi-stage pipelines that must stay in sync across hours of generation.  
   **Copy-paste example:** [examples/frame-clock-lock.md](examples/frame-clock-lock.md)

2. **Dual-path ComfyUI asset retrieval**  
   Checks local filesystem path first; falls back to ComfyUI HTTP `/view` endpoint for lossless PNG bytes when Windows indexing locks the file. Removes a common source of failed renders on local installs.

3. **Automatic master reference clock fallback**  
   If `m4b_inbox` is empty, generates a bit-exact synthetic clock so Wave C muxing does not halt during testing or partial runs.

4. **Ollama integration**  
   Local text stages pinned to host RAM so narrative or prompt stages stay offline and fast.

## Ecosystem role

These patterns address concrete failure modes that appear when people try to run sustained generative video or audiobook pipelines entirely on local hardware. The notes and the linked example are public so others hitting the same constraints (older GPUs, Windows file locking, clock drift) can adopt the fixes without starting from zero.

## Status

Public MIT. Atomic design notes plus one immediately reusable example. Full pipeline code remains on the private workstation; the patterns above are the reusable parts.

## License

MIT — see [LICENSE](LICENSE)
