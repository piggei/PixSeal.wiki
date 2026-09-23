# Roadmap

PixSeal development follows qualification evidence rather than a fixed feature checklist.

## Current priorities after Build44

### Broaden blind smartphone robustness

Build43 closes `A/front` while preserving the qualified A/mild/A-angle/B-front paths and all three control rejections. The remaining marked research cases are:

- `B/mild`;
- `B/angle`.

Future geometry work must preserve:

- all three control rejections;
- `A/front` Build43 HMAC PASS;
- `A/mild` Build42 HMAC PASS;
- `A/angle` and `B/front` Build41 HMAC PASS;
- Build37 scanner qualification;
- frozen Format-v3 behavior;
- locked Format-v4 pilot and data-channel definitions.

### Deterministic JPEG ingest — completed in Build44

Build43 discovered that Go 1.26's replacement `image/jpeg` decoder produces a different raster for the canonical smartphone JPEG corpus. Build44 now owns JPEG decoding through a deterministic pure-Go legacy decoder and has physically qualified Go 1.26.0 on the unchanged smartphone matrix. No geometry retuning was used to compensate for the upstream decoder change.

### Avoid unnecessary carrier changes

Current evidence does not justify increasing smartphone strength above 48 or redesigning the data channel. Several reference-assisted diagnostics and the Build41–43 physical PASS cases show that usable signal already survives.

### Maintain portability

The reusable core must continue to compile for Linux, Windows, Android, and iOS targets.

### Build a graphical frontend

A future GUI is planned, particularly for mobile use. It should remain a frontend over the qualified Go core rather than a separate algorithm implementation.

## Explicit non-goals for the next step

Do not reopen these areas without new evidence:

- Format-v3 wire format;
- locked v4 pilot identity;
- v4 whitening/HMAC domains;
- Hamming ECC solely because a geometry case fails;
- smartphone strength above 48 solely to compensate for registration;
- HMAC-guided geometry selection;
- memorization of the private physical corpus.
