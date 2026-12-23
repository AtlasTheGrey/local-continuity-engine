# Local Continuity Engine

Design notes for a local-first generative continuity engine (Carving Index / Red Rising pipeline).

## Target workstation (locked)

- GPU: XFX AMD Radeon RX 570 (8192 MB GDDR5, Polaris gfx803, 224 GB/s, PCIe 3.0 x16)
- CPU: Dual Intel Xeon E5-2670 (16 cores / 32 threads @ 2.60 GHz)
- RAM: 96 GB DDR3 ECC
- OS: Windows 10 Professional 64-bit (22H2)

## Key retrofits

1. **FFmpeg zoompan native `:fps=24` frame-clock lock**  
   Injects `:fps=24` directly inside the zoompan filter graph so output is exact integer frames with 0.0 ms drift. Camera motion tags map to deterministic trajectories.

2. **Dual-path ComfyUI asset retrieval**  
   Checks local filesystem path first; falls back to ComfyUI HTTP `/view` endpoint for lossless PNG bytes when Windows indexing locks the file.

3. **Automatic master reference clock fallback**  
   If `m4b_inbox` is empty, generates a bit-exact synthetic clock so Wave C muxing does not halt during testing.

4. **Ollama integration**  
   Local text stages pinned to host RAM.

## Status

Public MIT. These are the atomic design notes. Full pipeline code remains on the private workstation.

## License

MIT — see [LICENSE](LICENSE)
