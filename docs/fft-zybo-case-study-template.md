# FFT on Zybo/Zynq: FPGA Case Study

> Status: Draft. Replace every `[fill in]` item with measured project data before publishing.

## Project summary

One paragraph covering the problem, the target Zybo/Zynq board, the FFT size, the implementation approach, and the final verified result.

| Item | Detail |
|---|---|
| Target board/device | `[fill in]` |
| FFT size | `[fill in]` points |
| Number format | `[fixed-point format]` |
| HDL | `[Verilog/SystemVerilog]` |
| Tools | Vivado `[version]`, MATLAB `[version]` |
| Target clock | `[fill in]` MHz |
| Final status | `[simulation/hardware verified]` |

## The engineering problem

Explain:

- What the FFT needed to process
- Input/output format and throughput requirement
- Latency, clock, and resource constraints
- Why an FPGA implementation was appropriate

## Architecture

Add a block diagram and explain the data flow.

```text
Input samples → Input buffer → FFT processing → Scaling/reordering → Output
```

Document:

- Main RTL modules and their responsibilities
- Streaming or frame-based interface
- Control state machine
- Twiddle-factor storage
- Pipeline stages
- Reset and valid/ready behaviour

## Numerical design

Describe:

- Fixed-point width and Q format
- Rounding, truncation, and saturation
- Scaling strategy between FFT stages
- Expected numerical error against floating-point MATLAB

## RTL implementation

Show one small, relevant code excerpt and explain the decision behind it. Link to the full source repository instead of placing large files in the case study.

## MATLAB verification

Explain the repeatable verification flow:

1. Generate input vectors in MATLAB.
2. Run the same input through RTL simulation.
3. Export RTL results.
4. Compare magnitude, phase, or complex samples.
5. Report maximum and average error.

| Verification result | Value |
|---|---:|
| Test vectors | `[fill in]` |
| Maximum absolute error | `[fill in]` |
| Mean error | `[fill in]` |
| Pass tolerance | `[fill in]` |

Add one MATLAB-versus-RTL plot and one useful simulation waveform.

## Vivado implementation results

State the exact FPGA part and Vivado strategy used.

| Resource | Used | Available | Utilization |
|---|---:|---:|---:|
| LUT | `[fill in]` | `[fill in]` | `[fill in]%` |
| Flip-flop | `[fill in]` | `[fill in]` | `[fill in]%` |
| BRAM | `[fill in]` | `[fill in]` | `[fill in]%` |
| DSP | `[fill in]` | `[fill in]` | `[fill in]%` |

## Timing and performance

| Metric | Result |
|---|---:|
| Target clock | `[fill in]` MHz |
| Achieved clock | `[fill in]` MHz |
| Worst negative slack | `[fill in]` ns |
| Latency | `[fill in]` cycles / µs |
| Throughput | `[fill in]` samples/s |

## Problems and engineering decisions

Describe two or three real problems, for example:

- Fixed-point overflow or precision loss
- Timing failure in a butterfly stage
- Twiddle-factor or memory access bottleneck
- MATLAB/RTL output ordering mismatch

For each problem, explain the evidence, root cause, fix, and trade-off.

## Outcome

Summarize what was verified and implemented. Do not claim hardware validation unless it was tested on the board.

## What I would improve next

List practical next steps such as deeper pipelining, AXI-Stream integration, DMA, or a configurable FFT size.

## Project links

- Source code: `[link]`
- MATLAB scripts: `[link]`
- Vivado reports: `[link]`
- Contact: [Discuss a related project](https://muhammadbilal-fpga.github.io/blog/contact/)
