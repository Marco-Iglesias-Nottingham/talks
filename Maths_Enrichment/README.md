# Maths Enrichment Lecture

**Making the Invisible Visible with Maths — and making it faster with AI**
Marco Iglesias · 45 min + 5 min questions · undergraduate audience

- `slides.qmd` — the deck (clean-revealjs, same style as the research talks). Speaker notes with timings on every slide (press **S**).
- `index.qmd` — companion webpage (abstract, interactives, the maths, reading, credits).
- `ct-scanner.html` — interactive CT scanner: sinogram and Tikhonov reconstruction (λ = 0 is plain least squares, computed by filtered back-projection), number of directions, noise, regularisation λ, and an "error vs true object" readout. URL presets, e.g. `ct-scanner.html?n=90&noise=8&reveal=1&lam=6`; add `bp=1` to show the back-projection / FBP buttons.
- `pixels.html` — four-pixel CT puzzle (null space of the row/column measurement matrix).
- `sampling.html` — why sampling in high dimensions is hard: a random-walk (Metropolis) sampler on a toy Gaussian posterior, with a slider for the number of unknowns.
- `enrichment.css`, `web.css` — small style additions.
- `assets/` — figures (CT images from the *Inverse Problems* offer-holder deck; RTM figures and video from `RTM_DeepONet/`; 3D ERT figure from the RECOVER talk; INSIGHT emulator test figure).
- `_archive_previous_version/` — the earlier draft, kept for reference (ignored by Quarto).

## Story

1. Hook: cat shadow → forward vs inverse problems.
2. X-ray CT: Beer–Lambert ODE → line integrals → four-pixel linear system (rank deficiency) → Radon transform Ru = d → least squares and noise amplification (Hadamard) → Tikhonov regularisation → live CT scanner with λ.
3. Beyond straight lines: PDE-based inverse problems (ERT) → Bayesian view (posterior, MAP = Tikhonov) → why sampling in high dimensions is hard → ensembles and uncertainty in ERT (EKI).
4. Composites (RTM): video, defects, Darcy + moving boundary, full-model EKI (160 min).
5. AI: an emulator of the forward map, learned from input–output pairs; DeepONet as a learned separation-of-variables expansion; EKI with the emulator; 160 min → 52 s; check against the camera in a real experiment.
6. INSIGHT: landslide monitoring, first emulator milestone.
7. Take-home messages, questions.

## Render

From the repository root:

```
quarto render Maths_Enrichment/slides.qmd
quarto render Maths_Enrichment/index.qmd
```

Output goes to `docs/Maths_Enrichment/`. Maths is typeset with MathJax from the CDN (internet needed when presenting).
