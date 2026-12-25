# puretensor.systems

Source of https://puretensor.systems: one-command recipes for running new open models on RTX PRO 6000 cards,
where every number links to a public LocalMaxxing run and the Verified ones are marked.

- `index.html`: the hub, with two ways in.
- `localmaxxing/index.html`: the recipe list (one-command recipes, every number links to a public LocalMaxxing run, the Verified ones marked).
- `models/<recipe>/index.html`: one page per recipe, built by `tools/build_<recipe>.py` from the run records.
- `bench/index.html`: the benchmark board, generated from the public benchmark records.
  The public build carries scores and builds only: no hostnames, internal service names, verdict prose or source
  paths, and speed runs link to their LocalMaxxing runs.
- `assets/site.css`: the shared styles.

Static files, served by GitHub Pages.

Release: v0.3.3. Typography is served locally from `assets/fonts/`; font licenses are included alongside the files.
