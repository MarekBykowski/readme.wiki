### Fast Model FVP (Fized-Virtual-Platform)

* `Programmer’s View` (PV) models of processors and devices work at a level where functional behavior is **equivalent** to what a programmer would see using the hardware
* you can use the `PV` models for confirming software functionality, but you must not rely on the accuracy of cycle counts, low-level component interactions, or other hardware-specific behavior

Architecturally correct software **cannot tell between running on hardware and running on the model**.

For example it is possible to detect differences in the exact timings of instructions and bus transactions, effects of speculative prefetch and cache victim selection. SW that relies on it can detect the differences.

`Fast Models` can:
* Accurately model instructions.
* Correctly execute architecturally-correct code.

`Fast Models` cannot:
* Validate the hardware
* Model cycle counting
* Model timing sensitive behavior
* Measure software performance.
* Model bus traffic

### BSP (board-support-package)/SW stack for Corstone-1000 FVP and FPGA-based implementation on MPS3

My platform is `Arm Corstone-1000 Ecosystem FVP (Fixed Virtual Platform)`
My BSP is Cosrtone-1000 

### Modify, build and run

### Connect with ARM-DS