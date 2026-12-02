# GatesToGears Blog

This repository contains the Hugo source for the GatesToGears blog. The site is
built from `GatesToGearsblog` and deployed to GitHub Pages by GitHub Actions.

## Local preview

Install Hugo Extended 0.146.0, then run:

```bash
git submodule update --init --recursive
hugo server --source GatesToGearsblog --buildDrafts
```

The published site is available at <https://muhammadbilal-fpga.github.io/blog/>.
