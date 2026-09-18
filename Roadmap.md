# Roadmap

PixSeal development follows qualification evidence rather than a fixed feature checklist.

## Current priorities after Build41

### Broaden blind smartphone robustness

Build41 closes the first staged milestone but not the full smartphone envelope. Current open cases are:

- `A/front`: geometry basin not accepted;
- `A/mild`: geometry/data decode reached, HMAC still fails;
- `B/mild`: geometry basin not accepted;
- `B/angle`: geometry basin not accepted.

Future work should improve only the limiting stage while preserving:

- all three control rejections;
- current `A/angle` HMAC PASS;
- current `B/front` HMAC PASS;
- Build37 scanner qualification;
- frozen Format-v3 behavior;
- locked Format-v4 pilot and data-channel definitions.

### Avoid unnecessary carrier changes

Current evidence does not justify increasing smartphone strength above 48 or redesigning the data channel. Several reference-assisted diagnostics and the Build41 physical PASS cases show that usable signal already survives.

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
