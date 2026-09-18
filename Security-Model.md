# Security Model

PixSeal is a robust hidden-data channel, not a complete confidentiality system.

## What PixSeal provides

- keyed frame whitening;
- CRC32 damage detection;
- HMAC authentication;
- Hamming ECC against bounded bit errors;
- explicit geometric qualification before protected decoding in the experimental v4 physical path.

Format v3 uses an 8-byte truncated HMAC-SHA256 tag, providing at most approximately 64 bits of forgery resistance.

## What PixSeal does not provide

PixSeal does **not** claim:

- reviewed encryption;
- strong key-management infrastructure;
- statistical undetectability;
- resistance to a determined steganalyst;
- professional cryptographic audit;
- ownership/provenance semantics.

If confidentiality matters, encrypt the sensitive message before embedding it.

## Whitening is not encryption

PixSeal's key-derived whitening decorrelates frame bits from the raw frame representation. It is not intended to provide message secrecy.

## Authentication is not geometry search

For Format v4, HMAC must never be used to rank geometry. A candidate cannot be preferred merely because it happens to authenticate. Public pilot and structure must independently freeze the geometry first.

This rule is central both to the scientific validity of the physical research and to avoiding uncontrolled search behavior.

## Test keys

Public reproducible keys used by project tests are test constants, not personal or production credentials. Production deployments should use different keys and an explicit key-management policy.
