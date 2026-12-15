# NAM On Steroids 2.3.6 — draft preview

Experimental A2 inference optimizations shared with PNAM Player and NeuralAudio:
planar time-lane SIMD (AVX2+FMA, AVX, SSE2 and AArch64 NEON), direct layer writes,
vectorized output head, mirrored circular histories, padded tails, and direct
steady-state prewarm. The existing time-scaled dilation and phase-parallel
oversampling interfaces are retained. The previous core backend can be selected
by setting NAM_DISABLE_A2_PLANAR=1 before launching the host.

Core: 19df4d0067407d2ab6664fab169b8db00a841122. Techniques adapted from TONE3000 nam-a2-engine (MIT).

Unpublished draft; benchmark and parity validation pending. No claim of a
particular speedup. This release is independent of 3.0.0.
