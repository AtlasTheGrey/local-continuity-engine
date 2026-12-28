# Frame-Clock Lock Example

Copy-pasteable FFmpeg pattern that forces exact integer-frame output at 24 fps inside a zoompan graph. Eliminates the common drift that appears in multi-stage local generative pipelines.

## Minimal working filter

```bash
ffmpeg -i input.mp4 \
  -vf "zoompan=z='min(zoom+0.001,1.5)':d=25:x='iw/2-(iw/zoom/2)':y='ih/2-(ih/zoom/2)':fps=24" \
  -c:v libx264 -pix_fmt yuv420p -r 24 output.mp4
```

The `:fps=24` inside the zoompan filter (not only the output `-r 24`) is the critical part. It locks the filter graph itself to integer frames so downstream stages stay in sync.

## Why this matters for local pipelines

When chaining ComfyUI stills → FFmpeg camera moves → later audio or overlay stages, even small fractional-frame drift compounds. This pattern keeps the motion stage on an exact clock without requiring cloud rendering or external timing services.

## Test

On a short clip the output duration should match the expected integer-frame count exactly (e.g., 25 frames in → 25 frames out at 24 fps). Use `ffprobe -show_frames` to verify.
