# Profile repository setup

This repository is the profile README for [@Devanshiheree](https://github.com/Devanshiheree).

## 3D contribution chart

The `.github/workflows/profile-3d-contrib.yml` workflow uses `yoshi389111/github-profile-3d-contrib` on pushes, on demand, and daily at 18:00 UTC. It generates a light chart (`day.svg`) and a dark chart (`night.svg`) from `conf/github-profile-3d-contrib.json`, then publishes both files to the `output-3d-contrib` branch.

The `README.md` uses GitHub's `<picture>` element so visitors automatically see the chart matching their GitHub color theme.

## First-time activation on GitHub

1. Create a public repository named `Devanshiheree` under `@Devanshiheree`.
2. Push this repository to `main`.
3. In the repository on GitHub, open **Actions → Generate profile contribution visuals → Run workflow** (or wait for the automatic push trigger to finish) so the `output-3d-contrib` branch is created.
4. Ensure **Settings → Actions → General → Workflow permissions** allows **Read and write permissions** (the workflow also declares `contents: write`).
