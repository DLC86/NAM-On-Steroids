# NAM On Steroids 2.3.6 — draft preview

Experimental A2 inference optimizations shared with PNAM Player and NeuralAudio:
planar time-lane SIMD (AVX2+FMA, AVX, SSE2 and AArch64 NEON), direct layer writes,
vectorized output head, mirrored circular histories, padded tails, and direct
steady-state prewarm. The existing time-scaled dilation and phase-parallel
oversampling interfaces are retained. The previous core backend can be selected
by setting NAM_DISABLE_A2_PLANAR=1 before launching the host.

Core: e1378ef45458aba1f1df73357fee8df2be9e198f. Techniques adapted from TONE3000 nam-a2-engine (MIT).

Unpublished draft; benchmark and parity validation pending. No claim of a
particular speedup. This release is independent of 3.0.0.

## ARM-specific kernels

- Cortex-A72: dedicated NEON lane-FMA convolution and smaller time tiles (tuning candidate).
- Cortex-A76: pipelined eight-frame A2 Full assembly tap loop, including the delta convolution during weight ramps; Lite retains generic NEON.
- Homogeneous Linux ARM CPU detection at model construction; generic NEON fallback for unknown or heterogeneous CPUs and intrinsics fallback for unsupported assembly compilers.
- NAM_A2_PLANAR_ISA=neon, a72 or a76 selects a diagnostic schedule on AArch64.

Physical-board performance and callback latency are not yet established.

- Incremental planar history mirroring: copy only modified real samples, eliminating redundant full-mirror copies (especially small callbacks with large preallocated buffers).
