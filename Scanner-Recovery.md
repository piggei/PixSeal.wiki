# Scanner Recovery

Build37 closes the first complete blind Format-v4 physical scanner path.

## Pipeline

```text
print
  ↓
paper
  ↓
scanner
  ↓
JPEG/PNG acquisition
  ↓
blind artwork boundary
  ↓
tightly bounded affine refinement
  ↓
disjoint public-pilot qualification
  ↓
pilot-qualified geometry ensemble
  ↓
soft-Hamming data recovery
  ↓
HMAC
```

## Qualification behavior

The private scanner corpus contains an unmarked control and marked carriers. The required behavior is:

```text
control   → REJECT
marked-a  → authenticated payload
marked-b  → authenticated payload
```

The scanner path is considered qualified and must not be destabilized while smartphone research continues.

## Geometry discipline

The printed artwork boundary seeds the mapping. Public pilot partitions drive the bounded affine refinement and its validation. Protected frame contents and HMAC do not steer geometry.

## Regression gate

The public qualification target is:

```sh
make v4-build37-scanner-registration-test
```

Future builds are expected to preserve this checkpoint.
