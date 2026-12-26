# AKPLOGAN Credo Marc

Independent AI video and game developer in Benin. I build vertical
mini-drama series, short-form video channels, and mobile/web games,
working from a phone and free cloud GPUs.

## What I build

- **Vertical mini-drama** — original short drama series, with a current
  project built around realistic AI-generated shots and character
  continuity across episodes.
- **Short-form video** — three separate French-language TikTok channels,
  each with its own identity:
  - `@objetsencrise` — Objets En Crise, animated object comedy
    (4,391 followers, 101 public videos, measured 2026-12-25)
  - `@cartemystere0` — Carte Mystere, geography explainers
    (474 followers, measured 2026-12-22)
  - `@afriquelegendaire` — Afrique Legendaire, true stories told in
    French (316 followers, measured 2026-12-19)
- **Games** — puzzle and romance games designed for mobile and web,
  including a 100-level object-sorting game and a 200-level screw
  puzzle. Showcase: see the `marc-games-showcase` repository.

## Open video models on free GPUs

I run open video models on free cloud GPUs and publish measured notes,
not promises:

- [wan22-video-notes](https://github.com/cakplogan-cell/wan22-video-notes)
  — Wan2.2-TI2V-5B with ComfyUI on free Kaggle and Colab T4 GPUs:
  544x960, 81 frames, 25 steps, about 10-11 minutes per 3.375-second
  silent clip, with honest limits.
- `free-gpu-video-notes` — practical guide to free GPU quotas and traps
  for video generation: Kaggle, Colab, and Hugging Face.

## Next step

Benchmark Wan2.2 14B with ComfyUI on a single AMD Instinct MI300X
(192 GB GPU memory) under ROCm, and compare it honestly against the
free-T4 5B baseline: generation time, resolution, clip duration,
character consistency, and ROCm-specific setup issues. Results will be
published as they are measured.

## Method

Every number I publish comes from a real run or a dated measurement.
When something is not measured yet, it is said plainly instead of being
estimated.
