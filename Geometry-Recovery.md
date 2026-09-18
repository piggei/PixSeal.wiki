# Geometry Recovery

Physical and digital transformations can move the 8-pixel DCT lattice away from the coordinates used during embedding. PixSeal therefore treats geometry recovery as a first-class subsystem rather than relying on payload plausibility.

## Format-v3 geometry

The stable v3 decoder uses a bounded sequence of recovery banks: direct grids, quarter turns, fractional scales, affine hypotheses, mild projective hypotheses, fixed lattice-basis compositions, and arbitrary rotation.

These search budgets are deliberately finite. They are regression/performance constraints, not claims of universal recovery probability.

## Format-v4 geometry

Format v4 introduces an absolute public pilot so geometry can be selected independently of the protected frame.

The conceptual rule is:

```text
geometry proposal  ← public image structure / public pilot
geometry validation ← independent public-pilot evidence
protected decode   ← only after geometry is frozen
authentication     ← HMAC last
```

## Scanner path

The scanner decoder uses:

- printed artwork boundary detection;
- tightly bounded affine refinement;
- disjoint pilot proposal/validation partitions;
- a pilot-qualified multi-geometry data ensemble.

See [Scanner Recovery](Scanner-Recovery).

## Smartphone path

Smartphone captures require projective recovery and tolerate larger acquisition variability. Build41 uses:

1. bounded downsampling of very large captures;
2. structure-only artwork boundary selection;
3. bounded independent motion of all four corners;
4. proposal-only cyclic pilot fitting;
5. proposal-only physical-origin restoration;
6. a frozen shortlist;
7. held-out pilot qualification;
8. complete-pilot origin/score/margin checks;
9. a diverse two-geometry ensemble;
10. optional Build40 residual correction;
11. unchanged soft-Hamming and HMAC decoding.

## Why ensemble diversity matters

Two near-identical geometric hypotheses do not provide useful uncertainty coverage. Build41 requires the two ensemble members to be separated by at least:

```text
max(0.75 px, 0.20 × observed DCT-block scale)
```

The goal is to bracket remaining sub-pixel registration uncertainty rather than average two copies of the same local optimum.

## Residual warp

Build40 adds a strictly bounded smooth quadratic residual field on top of the global projective solution. It is fitted from proposal-only pilot controls, validated on held-out pilot tiles, and capped at six canonical pixels.

Build41 retains this layer unchanged. In the two current smartphone physical PASS cases the residual is attempted but **not applied**, because held-out evidence does not justify it.
