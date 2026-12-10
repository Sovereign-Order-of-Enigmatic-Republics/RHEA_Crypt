# RHEA_Crypt public security notes

This repository currently documents a non-production design; it does not expose the implementation needed for a cryptographic code audit.

## Claim boundaries

- The public magic header is a format identifier, not an authenticator. Authenticity must come from successful AEAD tag verification or a digital signature.
- Lorenz dynamics are deterministic for fixed initial conditions. They may be used as a mixing or state-evolution layer, but they do not create cryptographic entropy. Password-derived keys should be rooted in a standard memory-hard KDF such as Argon2id or scrypt, with operating-system CSPRNG salts and nonces.
- Ordered epoch numbers prevent within-file reordering only when they are authenticated as AAD. Whole-file replay protection additionally requires persistent external state, such as an authenticated monotonic counter or replay database.
- CUDA acceleration is a performance property, not a security property. CPU and GPU implementations must be tested for identical canonical outputs.

## Minimum production validation

1. Publish or privately audit the exact source and dependency lockfile.
2. Add known-answer tests for key derivation and file framing.
3. Test wrong passwords, modified headers, modified ciphertext, modified tags, truncation, reordered epochs, duplicated epochs, nonce reuse, and whole-file replay.
4. Fuzz the parser and enforce bounded lengths before allocation.
5. Use atomic output replacement and never release unauthenticated plaintext.
6. Obtain independent cryptographic review before changing the current non-production label.
