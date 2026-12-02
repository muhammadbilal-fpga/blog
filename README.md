# GatesToGears

FPGA engineering portfolio and technical blog by **Muhammad Bilal**, an FPGA engineer with 2.5 years of hands-on experience in Zybo/Zynq development, Verilog/SystemVerilog RTL, AMD-Xilinx Vivado, and MATLAB-based verification.

**Live site:** [muhammadbilal-fpga.github.io/blog](https://muhammadbilal-fpga.github.io/blog/)

## What the site covers

- FPGA project case studies with architecture and implementation results
- Verilog and SystemVerilog RTL design
- Vivado simulation, synthesis, implementation, and timing review
- MATLAB reference-model comparison
- Practical FPGA engineering articles

## Current case study

The first case study covers an **FFT implementation on Zybo/Zynq**. It will document:

- Hardware architecture and numerical format
- RTL module structure
- MATLAB versus RTL output comparison
- Vivado resource utilization
- Timing results and design trade-offs

The working template is available at [`docs/fft-zybo-case-study-template.md`](docs/fft-zybo-case-study-template.md).

## Technology

- [Hugo](https://gohugo.io/) static-site generator
- [Hugo Coder](https://github.com/luizdepra/hugo-coder) theme
- GitHub Actions deployment
- GitHub Pages hosting

The Hugo source is in [`GatesToGearsblog`](GatesToGearsblog).

## Local development

### Prerequisites

- Git
- Hugo Extended 0.146.0 or a compatible newer version

### Preview the site

```bash
git clone --recurse-submodules https://github.com/muhammadbilal-fpga/blog.git
cd blog
hugo server --source GatesToGearsblog --buildDrafts
```

Open `http://localhost:1313/blog/` in a browser.

If the repository was cloned without submodules:

```bash
git submodule update --init --recursive
```

## Content structure

```text
GatesToGearsblog/
├── assets/css/          Custom site styling
├── content/             Pages and technical articles
├── layouts/             Homepage and layout overrides
├── static/              Static assets
└── hugo.toml            Site configuration
```

## Publishing

Pushes to `main` trigger the workflow in `.github/workflows/deploy-hugo.yml`. The workflow builds the Hugo site and deploys it to GitHub Pages.

## Contact

For an FPGA project inquiry, use the [contact page](https://muhammadbilal-fpga.github.io/blog/contact/) or open a non-confidential [GitHub issue](https://github.com/muhammadbilal-fpga/blog/issues/new?title=FPGA%20project%20inquiry).
