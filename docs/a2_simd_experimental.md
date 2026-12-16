# A2 SIMD integration for NAM On Steroids 3.0.0

This integration retains the modular 3.0.0 editor, routing and independent stock/parametric engine namespaces. Both Core submodules now pin the same shared planar A2 revision e1378ef45458aba1f1df73357fee8df2be9e198f. The original experimental A2 wrapper's mutable HyperA2/FiLMA2 and 100 ms smoothing changes are retained. The stable 2.3.6 version numbers and packaging are not copied over 3.0.0; shared backports and native update indication are adapted to the 3.0 editor.

Use NAM_DISABLE_A2_PLANAR=1 before model construction to compare the interleaved fast path, or NAM_DISABLE_A2_TURBO=1 to disable the A2 turbo optimization. The core-level tests passed on prior supported builds; this combined plugin must pass its own native builds and integration checks. No plugin performance result is claimed yet.
