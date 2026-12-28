# A conservative OBS filter chain

Start with even front light, fixed exposure and a neutral white balance. Record ten seconds without filters for comparison. Apply these in source filter order from top to bottom. Skip any stage that solves no visible problem.

| Order | Filter | Starting point | Watch for |
|---|---|---|---|
| 1 | Crop/Pad | Relative, zero on all edges. Increase top in 8 px steps to remove browser chrome. | Leave room above moving hair. Avoid cropping twice in Transform. |
| 2 | Color Correction | Gamma, contrast and brightness at 0. Raise gamma by 0.03 for dark midtones, then try contrast +0.02. | Compare skin, white fabric and shadow detail. Check the entire range of looks. |
| 3 | Apply LUT | Optional. Use a licensed LUT for your input color space at amount 0.10. | Skip if the generated scene already has a strong grade. Look for clipped highlights. |
| 4 | Sharpen | Start at 0.03 and compare at output size. | Reduce to zero if outlines shimmer or fine textures crawl. |

## Microphone

Use headphones. Set hardware gain first, aiming for conversational peaks around −12 dBFS. Add noise suppression only for steady background noise. Start an expander at 2:1, threshold −45 dB, attack 10 ms and release 120 ms. Raise the threshold slowly until pauses quiet down without losing word endings. Follow with a compressor at 3:1, threshold −18 dB, attack 6 ms and release 100 ms. Add output gain only after listening. Place a limiter last at −2 dB with 60 ms release. Retest loud laughter and quiet speech, then check sync on a recording.

[OBS filters](https://livegen.ai/guides/obs-filters) · [Window capture](https://livegen.ai/guides/obs-live-face-swap)
