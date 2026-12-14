# VGG16 on a Reconfigurable 8×8 Systolic Array

**UC San Diego · ECE 284 (Low Power VLSI Implementation for Machine Learning) · Fall 2026 · Team Phoenix**
Team: Devvrat Desai, Ashita Bhardwaj, Anirudha Shrinivas, Kshitij Kanade, Amit Kshirsagar, Aashman Chalishazar

An 8×8 systolic array of 4-bit MACs, written in Verilog, that runs one convolution layer of a 4-bit
quantization-aware-trained VGG16 on CIFAR-10. On top of the baseline weight-stationary design the team added three
architectural enhancements ("alphas"), differential video-frame processing, and mapped the design to an Intel
Cyclone IV GX FPGA.

**Documents:** [Poster](ECE284_Poster.pdf) · [Final report](ECE284_Final_Report.pdf) · [FPGA report](ECE284_FPGA_Report.pdf)

## Results

| | Vanilla (WS only) | + Alpha 1 (WS/OS) | + Alpha 2 |
|---|---|---|---|
| Fmax, slow 100 °C corner (MHz) | 134.61 | 114.13 | 110.41 |
| Core dynamic power, 20% activity (mW) | 96.22 | 170.51 | 182.97 |
| Logic elements | 4,640 | 8,941 | 9,493 |
| Peak throughput (GOPS) | 17.2 | 14.6 | 14.1 |
| Efficiency (GOPS/W, dynamic power) | 179 | 85.7 | 77.2 |

FPGA numbers are for the accelerator core on a Cyclone IV GX EP4CGX150DF31I7AD (Quartus Prime 20.1 Lite, 100 MHz constraint).

- **Model:** VGG16 with 4-bit activations and 4-bit weights reaches **92.04%** on CIFAR-10; a 4-bit ResNet20 reaches **90.38%** and runs on the same RTL.
- **Verification:** **0 mismatches** against the software model, element by element, in both weight-stationary and output-stationary modes; one self-checking unit testbench per module.
- **Alpha 1, reconfigurable dataflow:** one mode bit switches the same array between weight-stationary (WS) and output-stationary (OS).
- **Alpha 2, simultaneous loading and execution:** a WS partial sum needs only 11 of its 16 bits, so the spare 5 bits carry weights down the array while it computes. Weight load drops from **26 to 8 cycles** per kernel position; the full WS run from **1,774 to 1,029 cycles (−42%)**.
- **Alpha 3, scalable and low power:** array size and bit widths come from one config file (bit-exact at **12 shapes, 2×2 to 64×64**); clock-enabled partial-sum registers cut core dynamic power by **13%** for 1.8% more logic.
- **Differential video frames:** processing frame differences (Yᵢ = Y₀ + W·ΔXᵢ) cuts array passes from **72 to 45** and cycles by **35%**, with bit-exact outputs.
- The team also built and measured six further ideas (zero gating, weight replay, window streaming with zero-skipping, registered products, column enables, pin reduction) and kept only those worth their cost; see Table 3 of the report.

## My contribution (Kshitij Kanade)

- **Model side (Python / PyTorch):** quantization-aware training of the 4-bit VGG16 (92.04%) and ResNet20 (90.38%),
  squeezing the mapped layer to 8 input and 8 output channels without batch norm so it fits the array without tiling,
  and exporting the activations, weights and expected outputs that drive the RTL testbenches.
- **FPGA side:** mapping the accelerator core to the Cyclone IV GX with Quartus Prime, and the synthesis, timing and
  power runs (including simulated-switching power analysis) behind the Fmax, power and area figures above.
- The RTL, the alphas, verification, the differential-frame design and the documents were joint team work.

## Source code

The RTL, testbenches and training notebooks are in the team's repository,
[devvratdesai/ECE284_Team_Phoenix](https://github.com/devvratdesai/ECE284_Team_Phoenix), which is private:
sharing course code outside the class needs the instructor's permission. Access can be provided on request.

## Tools

Verilog · Icarus Verilog · Intel Quartus Prime 20.1 Lite · PyTorch (quantization-aware training) · Python
