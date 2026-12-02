# GatesToGears content plan

## 1. How I Verified an FPGA FFT Against MATLAB

**Goal:** Demonstrate verification discipline to potential clients.

Outline:

1. FFT project requirements
2. Creating MATLAB reference vectors
3. Exporting vectors for RTL simulation
4. Matching fixed-point formats
5. Automating RTL-versus-MATLAB comparison
6. Error metrics and pass criteria
7. Bugs found by the comparison
8. Final verification results

Required visuals: verification-flow diagram, comparison plot, and one waveform.

## 2. Fixed-Point FFT Design on Zynq: Precision vs FPGA Resources

**Goal:** Show numerical and architectural decision-making.

Outline:

1. Why floating point was not selected
2. Choosing word width and Q format
3. Growth through butterfly stages
4. Rounding, truncation, and saturation
5. MATLAB quantization experiment
6. DSP/LUT/BRAM utilization for selected widths
7. Accuracy-versus-resource comparison
8. Final design choice

Required visuals: FFT stage diagram, error chart, and resource comparison table.

## 3. From RTL to Bitstream: A Practical Vivado Workflow for Zybo

**Goal:** Show end-to-end FPGA implementation capability.

Outline:

1. Project structure and constraints
2. RTL simulation before synthesis
3. Reading synthesis warnings
4. Resource-utilization review
5. Timing constraints and timing reports
6. Common implementation failures
7. Bitstream generation and board checks
8. Reproducible handoff checklist

Required visuals: workflow diagram, utilization report excerpt, and timing-summary excerpt.
