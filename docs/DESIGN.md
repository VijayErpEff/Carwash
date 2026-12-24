# Design

Source of truth: `app/globals.css`.

## Palette
Light theme. Cool white surfaces (`--bg`, `--bg-2`, `--surface`), blue-tinted ink (`--ink`, `--muted`), electric blue brand (`--brand`, `--brand-ink`, `--brand-deep`), brushed steel (`--chrome-1` to `--chrome-4`), `--success`, `--danger`.

## Type
Archivo (display, width axis), Hanken Grotesk (body), JetBrains Mono (labels). 1.25 scale, `--step--2` to `--step-5`, plus `--display`.

## Spacing, shape, motion
`--s-1` to `--s-10`, radii `--r-1` to `--r-4`, shadows `--shadow-1`, `--shadow-2`. Durations `--dur-1` 150ms to `--dur-4` 640ms. Scroll reveal is an enhancement only (`components/Reveal.tsx`, `RevealInit.tsx`).
