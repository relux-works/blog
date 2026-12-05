---
title: "A post-quantum keyring from 24 words: hybrids, a hash-based root, and the Secure Enclave"
description: "How vaultward-pq derives post-quantum keys from a recovery phrase and a recipe, what hybrids cost on ARM64, and where the Lean 4 verification boundary lies."
slug: "post-quantum-deterministic-keyring"
lang: "en"
authors:
  - name: "Alexis Grigoryev"
    title: "CTO / Founding Engineer, Relux Works"
    links:
      - "https://www.linkedin.com/in/alexis-grigoryev-22bab159/"
aiSystems:
  - "Claude Opus 5.5"
  - "OpenAI Codex"
  - "Gemini 4 Neon"
---

On one work laptop, an engineer keeps archives that must stay secret for 10-30 years, along with working keys for daily authentication, single sign-on (SSO), and encrypting secret stores. A 24-word recovery phrase written on paper is the fallback if the machine is lost. The quantum threat affects these keys on two different timelines.

Encryption faces the Harvest Now, Decrypt Later (HNDL) attack. An adversary who copies today's traffic or a store snapshot containing key-exchange material can store it cheaply and open it with a quantum computer in 10-20 years, or sooner if cryptanalysis of elliptic-curve cryptography (ECC) makes a breakthrough. Long-lived secrets therefore need hybrid key exchange and 256-bit encryption today.

Digital signatures fall outside HNDL: a signature recorded today does not let anyone retroactively impersonate its author. Their risk lies in future forgery of long-lived trust roots, such as release keys and revocation anchors, and in the long migration window for protocols, clients, and hardware (we use 5-10 years as a planning baseline).

We built `vaultward-pq` for these jobs: a local, cloud-free Rust keyring for post-quantum and classical keys. From the 24 words, an entry name, and a recipe (plus a passphrase, if one was set), the tool always derives the same keys. Its policy core is verified in Lean 4, a system for machine-checking proofs, and the master seed on disk is wrapped with a key from Apple's Secure Enclave, the Mac's isolated security coprocessor.

We measured two classical baselines on the Curve25519 elliptic curve (X25519 key exchange and Ed25519 signatures) and four post-quantum variants. Key exchange involves a key encapsulation mechanism (KEM): the sender wraps a random secret under the recipient's public key and sends the ciphertext, and the recipient extracts the secret with its private key.

The post-quantum schemes come from two families of Federal Information Processing Standards (FIPS) published by the U.S. National Institute of Standards and Technology (NIST). The fast family uses module lattices: ML-KEM-768 (Module-Lattice-Based Key-Encapsulation Mechanism, FIPS 203) for key exchange and ML-DSA-65 (Module-Lattice-Based Digital Signature Algorithm, FIPS 204) for signatures. The slow family is SLH-DSA (Stateless Hash-Based Digital Signature Algorithm, FIPS 205), which relies only on the security of hash functions.

The table reports median times from one Rust `--release` binary on Apple Silicon (ARM64): a single thread, warm-up runs, a guard that keeps the optimizer from discarding the computation, pure software without Touch ID (Apple's fingerprint sensor), and SLH-DSA in deterministic mode. Parentheses give the repeat count `n`; ratios and deltas are relative to the classical baseline for the same role.

| Scheme | Public key | Signature or ciphertext | Sender | Receiver |
|---|---|---|---|---|
| Ed25519 (signature baseline) | 32 B | 64 B | sign 0.039 ms (`n=500`) | strict verify 0.062 ms (`n=500`) |
| X25519 (key-exchange baseline) | 32 B | 32 B (ephemeral) | key generation and exchange 0.056 ms (`n=500`) | exchange 0.035 ms (`n=500`) |
| X25519 + ML-KEM-768 | 1,216 B (`38x`) | 1,120 B (`35x`) | encapsulate 0.066 ms (`n=300`), `+10 us`, `+18%` | decapsulate 0.051 ms (`n=300`), `+16 us`, `+46%` |
| Ed25519 + ML-DSA-65 | 1,984 B (`62x`) | 3,373 B (`~53x`) | sign 0.187 ms (`n=200`), `~4.8x` | full verify 0.095 ms (`n=300`), `+33 us`, `~1.5x` |
| SLH-DSA-SHA2-128s | 32 B | 7,856 B | sign 805.6 ms (`n=5`) | verify 0.755 ms (`n=50`) |
| SLH-DSA-SHA2-192s | 48 B | 16,224 B | sign 1,469.4 ms (`n=3`) | verify 1.204 ms (`n=30`) |

In CPU time, hybrid key exchange barely differs from the classical baseline: 10 microseconds more for the sender and 16 for the receiver, and the 1,120-byte ciphertext fits in the payload of a single Ethernet frame. The hybrid signature is about 53 times the size of an Ed25519 signature, yet it takes 0.187 ms of CPU to sign and adds 33 microseconds to full verification (in a live login, Touch ID sets the delay anyway).

SLH-DSA-SHA2-192s takes 1.47 s to sign and produces a 16,224-byte signature, roughly 7,860x slower than the hybrid; the 128s variant is 4,310x slower. That is too heavy for frequent requests, but it suits a rarely used trust root: the public key takes 48 bytes and verification runs in 1.20 ms.

## Three layers of primitives instead of a bet on one kind of math

Module-lattice schemes were standardized only recently, and a new attack on lattices would break a purely post-quantum keyring as suddenly as a quantum computer breaks ECC. So `vaultward-pq` splits its algorithms into three layers with independent assumptions.

The foundation rests on hashes and 256-bit symmetric cryptography: AES-256-GCM (the Advanced Encryption Standard in Galois/Counter Mode, an authenticated cipher), the SHA-256 and SHA-3 Secure Hash Algorithms, HKDF-SHA256 (a key derivation function built on SHA-256), SHAKE256 (a SHA-3 hash with output of any length), and stateless SLH-DSA signatures built on hash functions and Merkle trees.

The core rejects nine suites from four families, failing closed: AES-128, RSA public-key cryptography, the SHA-1 and MD5 hashes, and classical ECC without a versioned envelope. Against AES-128, Grover's algorithm, the generic quantum search attack, speeds up brute force quadratically only in the theoretical count of quantum oracle queries (2^64 versus 2^128 for AES-256), not in CPU operations.

Grover also parallelizes poorly (across `P` machines, circuit depth falls by a factor of `sqrt(P)`) and runs into NIST's `MAXDEPTH` cap on serial circuit depth, so a real attack on AES-128 is harder. The policy still requires AES-256: on the AES-NI and ARMv8 Crypto hardware instructions, a margin of about 128 bits costs 14 rounds instead of 10.

The second layer holds the everyday hybrids. In Ed25519 + ML-DSA-65, both halves are verified under a strict logical AND over a shared transcript that includes a domain tag, the full 1,984-byte composite key, and the ML-DSA context. A forgery requires breaking both families, and truncating or substituting the key leads to rejection.

In X25519 + ML-KEM-768, a SHA3-256 combiner mixes both secrets into a 32-byte key together with a domain tag, the ML-KEM ciphertext, and all the public keys: ML-KEM, ephemeral X25519, and static X25519. Swapping a key or repackaging the ciphertext produces a different final key.

The third layer isolates platforms with no post-quantum operations: the P-256 elliptic curve in the Secure Enclave, and the secp256k1 curve in Namecoin (a name-registry blockchain) and Nostr (a decentralized social protocol). None of these keys ever becomes a trust root, and the protection mechanism is matched to each boundary.

The Secure Enclave P-256 key is isolated by a versioned, crypto-agile wrap envelope with no root signature. The Nostr key carries a cross-signature from the SLH-DSA root, which any client that knows the root can verify. Namecoin anchors the root through a hash commitment and a revocation seal.

A Namecoin record is limited to 520 bytes, and an SLH-DSA-192s signature (16,224 bytes) does not fit. So the record stores a 32-byte domain-tagged SHA-256 hash as the commitment to the root, and the workflow creates a 34-byte pay-to-witness-script-hash (P2WSH) output hiding a 35-byte script, `OP_SHA256 <H> OP_EQUAL`, where `H` is the hash of a secret 32-byte preimage derived from the seed.

While the preimage stays secret, the output remains unspent and the key stays valid. To revoke the key for good, the owner reveals the preimage once and spends the output without any curve signature. Any verifier checks `SHA-256(preimage) == H` and sees a post-quantum-resistant revocation.

## Deriving keys from a recipe instead of a BIP-32 tree

The classical key tree grown from a phrase is defined by BIP-32 (Bitcoin Improvement Proposal 32), the hierarchical deterministic wallet standard. Its public branch derives child public keys from the parent's extended public key (`xpub`) by adding curve points. Lattices and hash trees have no such operation.

We also rejected the hardened branch of BIP-32 and SLIP-0010 (SatoshiLabs Improvement Proposal 10, its multi-curve counterpart), both built on HMAC-SHA512, a hash-based message authentication code over SHA-512. They output a 32-byte scalar, while post-quantum schemes need seeds of different widths: 64 bytes for ML-KEM-768, 48 for SLH-DSA-128s, 72 for SLH-DSA-192s, and two 32-byte subseeds for the hybrid signature.

Both also hardcode classical curve constants and, for `secp256k1` and `P-256`, a curve-order check. SLIP-0010 skips that check for `ed25519` but still bakes in the `"ed25519 seed"` constant and a 32-byte output.

Numeric paths such as `m/44'/0'/0'` know nothing about recipe, slot, algorithm, or epoch, so two tools on the same index silently receive the same key. Without `xpub`, the tree loses its advantage over flat derivation.

In `vaultward-pq`, each key is derived in one step from the master seed and a description of its purpose. From BIP-39, the recovery-phrase standard, we kept only the first step: 24 English words (256 bits of entropy) and an optional ASCII passphrase pass through PBKDF2-HMAC-SHA512 (Password-Based Key Derivation Function 2, 2,048 iterations) and yield a 64-byte master seed.

The topology comes from a recipe in a closed subset of TOML, a plain configuration format: at most 16 KiB and 16 slots, with no cycles, scripts, imports, or variables.

The `personal-sovereign-pq/v1` profile describes 8 distinct slots: an SLH-DSA-192s root, a hybrid signature for SSO and access rights, hybrid key exchange for the vault, an AES-256-GCM key-encryption key, a cold Namecoin key, a dedicated `OP_SHA256` seal slot, a hot Namecoin key that never overlaps the cold one, and a Nostr key cross-signed by the root.

A single-level key derivation function (KDF) built on HKDF-SHA256 or SHAKE256 takes the protocol version, recipe name, root entry name, slot, algorithm, epoch, and a subtag. Length prefixes keep concatenations such as `("a/b", "c")` and `("a", "b/c")` from colliding, and the output is cut to the seed width each scheme needs.

The root entry name (2-64 characters, such as `id/personal` or `svc/auth-prod`) separates identities and environments derived from a single paper backup. The epoch rotates a slot's key without changing the 24 words and still allows offline derivation of the old key for archives.

Recovery on a new laptop requires the 24 words (plus the passphrase), the entry name, and the recipe: either the name of a built-in profile or a non-secret `.vwrecipe` file with changed slots and epochs.

## The Secure Enclave at the boundary and three custody commands

The core and the command-line tool reach the hardware module only through abstract Rust interfaces such as `EnclavePort`. If a recipe demands hardware custody, running against the software stub fails closed with no silent fallback. On macOS, a thin Swift helper implements the interface.

The seed is wrapped with an Elliptic Curve Integrated Encryption Scheme (ECIES). The Secure Enclave creates a `P-256` key bound to this Mac and its current set of enrolled fingerprints.

To seal, the tool generates a one-time `P-256` key pair, a random salt, and a nonce (a single-use value). It derives an AES-256-GCM key through Diffie-Hellman key agreement and HKDF-SHA256, encrypts the seed and authenticates eight metadata fields, and then destroys the one-time private key.

The `.sealed` file is written atomically with owner-only permissions. The `frozen` and `revoked` flags sit in the clear, outside the protected metadata, so that freezing never corrupts the ciphertext.

Because of limits in the Secure Enclave itself, the `.sealed` wrapper stays classical `P-256`. It holds against ordinary laptop theft, but not against an offline break by a future quantum computer that obtains the `.sealed` file and the enclave's public key.

Unsealing the seed to sign, decapsulate, or reveal the seal requires a fresh Touch ID check with no caching, bound strictly to the currently enrolled fingerprints. The finite state machine (FSM) then returns the entry to `Locked`. If the fingerprints enrolled on the Mac change, the hardware key stops working and the keyring must be initialized again from paper.

A local entry is always in one of three states: `Locked`, the temporarily frozen `Frozen`, or the terminal `Revoked`. During the first test with Touch ID, the old revoke tore down the wrapper without confirming user presence, so we split management into three commands:

1. `freeze` (`Locked -> Frozen`): an instant, reversible emergency stop without Touch ID. It sets `frozen = true`, bypassing the coarse lock and the macOS Keychain, so it works even over Secure Shell (SSH) while another process waits for biometrics. In `Frozen`, signing, decapsulation, seal operations, and rewrites get `CUSTODY_FROZEN`, and the ordinary `Lock` operation leaves the flag set. The cleartext flag stops scripts and agents but not an attacker running as the same user.
2. `unfreeze` (`Frozen -> Locked`): clears the flag after live owner authentication with Touch ID, or with the macOS password when the lid is closed or the fingerprints have changed.
3. `revoke --confirm-revoke` (`Locked|Frozen -> Revoked`): requires the flag plus live confirmation (Touch ID or the macOS password) inside the helper before the key is deleted from the Keychain and `revoked = true` is written. If the user cancels, disk and Keychain stay unchanged. `Revoked` irreversibly blocks the local entry (`CUSTODY_REVOKED`). This disables only this device: the 24 words on paper remain valid, and global revocation goes through the `OP_SHA256` seal or epoch rotation.

## What Lean 4 proves and what broke outside it

The verification boundary runs through three layers. Inside Lean 4 sits `vaultward-pq-core`, a Rust core with no standard library and no `unsafe` code: the recipe policy validator, the packing of the KDF header and fields, and the custody state machine. The Charon and Aeneas tools translate it into Lean 4, where 27 theorems are proved with no skipped proofs and no external solvers, on top of 3 standard Lean axioms.

The theorems prove injectivity of the KDF input encoding (different domain descriptions always yield different input buffers), rejection of the nine banned suites, disjoint cold and hot slots, mandatory SLH-DSA cross-attestation, the logical AND of the hybrids, no fallback to the stub, the properties of `Frozen`, and the absorbing `Revoked` state, which nothing can leave.

The second layer consists of the `libcrux` implementations of ML-KEM-768 and ML-DSA-65, verified separately with the `hax` toolchain and the `F*` proof language. We checked them byte for byte against NIST Automated Cryptographic Validation Protocol (ACVP) vectors (70/70 for ML-KEM-768, 25/25 keys and 30/30 signatures for ML-DSA-65) and ran differential tests against independent crates.

Outside Lean 4 remain the `vaultward-pq-recipe` TOML parser, `fips205` (SLH-DSA), the classical crates, the Rust shell, the Swift helper, macOS, the Keychain, and the Touch ID sensor. The project has 142 Rust tests plus 2 doctests, and no RustSec-listed vulnerabilities affect the project.

Past the core boundary, four real problems turned up. First, by default `libcrux` does not wipe signing and decapsulation keys when their memory is released, so we wrapped them in types that implement `ZeroizeOnDrop` and redact their debug output.

Second, an `SLH-DSA` audit with ACVP vectors and corruption tests caught the prerelease `slh-dsa` crate printing the secret seed in its debug output and missing a corrupted public-key root. We rejected it before adoption in favor of `fips205`, which has no `unsafe` code, zeroizes secrets, checks the root, and fully matches ACVP, and we added a root-corruption test.

Third, on macOS, calling the legacy Secure Enclave API and the Data Protection Keychain from a command-line binary without an `.app` bundle fails with `OSStatus -34018` because the binary lacks app signing entitlements. Switching to CryptoKit's `SecureEnclave.P256.KeyAgreement` fixed it.

Fourth, dropping the coarse lock in favor of `freeze` opened a race caught during cross-vendor review. Process A ran `unfreeze` on an unfrozen entry and waited for Touch ID, process B called `freeze`, and A's naive code reset the flag to `false` after biometrics. Now `unfreeze` captures the flag before Touch ID: if a new freeze arrives during the prompt, `unfreeze` fails closed with `CUSTODY_FROZEN`, covered by a regression test.

One residual case is known. If the entry was already frozen before `unfreeze` started and a second `freeze` arrives during the dialog, a boolean snapshot cannot tell the difference. Catching any concurrent change requires a monotonic version counter on the entry, incremented on each `freeze`, plus an atomic comparison of that counter when writing to disk.

## What this architecture does not solve

The `.sealed` wrapper stays classical `P-256` until the Secure Enclave gains post-quantum operations. The `EnclavePort` interface exists for that migration: when post-quantum hardware arrives, one adapter changes, and the 24 words and the recipe stay the same.

An attacker with the same user's privileges or `root`, able to write to disk and memory, can get around the cleartext `frozen` flag, although unsealing the seed in hardware still requires Touch ID. The OS kernel, the Swift runtime, and the Touch ID sensor sit outside the Lean 4 proofs.

The paper backup remains a critical custody point. Losing both the laptop and the paper loses the keys for good, and a leak of the 24 words without a strong offline passphrase hands the keyring to an attacker who knows the entry name and recipe.

Finally, a local keyring cannot make external services verify post-quantum signatures. GitHub SSH, the Secure Enclave, and classical transaction ledgers accept only elliptic curves and check neither SLH-DSA cross-signatures nor `OP_SHA256` seals on their own. Until an external platform upgrades, these guarantees hold only between parties who voluntarily check the classical key against the post-quantum trust root on top of that service.
