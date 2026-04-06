# ProofOfMe — Postmortem

The ProofOfMe specification describes a privacy-preserving identity verification system: prove age or humanity online without revealing identity, anchored in decentralized trust.

After extensive analysis, we've concluded the specification as written **cannot be built**. This document explains why, and what is actually solvable.

This is not a failure of engineering. It is an information-theoretic constraint that every serious attempt at private, decentralized, unique-identity systems eventually hits.

---

## The spec's core promises

The specification promised all of the following simultaneously:

1. **Anonymous** — no identity data collected or stored
2. **Biometric-bound** — tokens can't be shared
3. **Short-lived** — 30-day expiration
4. **Offline-capable** — no internet required at verification
5. **Decentralized** — no single controlling entity
6. **Uncorrelatable** — two uses can't be linked
7. **Open protocol** — anyone can build compliant hardware
8. **Accessible** — free QR card, no personal device needed

Several of these are achievable in isolation. In aggregate, they are contradictory.

---

## The impossibility chain

### Step 1: Non-shareability requires biometric binding

If the token is a printed card or an unbound credential, it can be photocopied or transferred. Rate limits and expiration reduce damage but do not preserve "one human, one identity."

Binding the token to a biometric — the spec's chosen approach — is the only way to make it non-transferable without requiring specialized hardware the user carries at all times.

### Step 2: Biometric binding requires cross-device matching

Enrollment happens once at a trusted station. Verification happens later at a user's home or a public terminal, typically using different hardware.

For the protocol to work, the biometric captured at enrollment must match the biometric captured at verification — potentially on a completely different sensor.

### Step 3: Cross-device matching requires canonical encoding

Different fingerprint sensors (optical, capacitive, ultrasonic) capture the same finger differently. Different face cameras produce different depth maps. Phone biometric hardware locks templates inside secure enclaves that cannot be exported by design.

For enrollment and verification templates to match, **both devices must produce the same canonical representation of the same biometric**.

Real-world cross-sensor fingerprint matching accuracy, even with ISO/IEC 19794-2 standardized templates, is approximately **85-92%**. Same-sensor matching exceeds 99%. A hash-based comparison (as in the spec) requires exact match, not approximate — so fuzzy matching is mandatory, and fuzzy matching weakens the security guarantee.

### Step 4: Canonical encoding requires centralization

Every path to canonical cross-device biometric encoding leads to centralization:

| Approach | Why it fails the privacy goal |
|---|---|
| Mandate identical sensors industry-wide | Politically impossible; manufacturers compete on proprietary tech |
| Locality-sensitive / fuzzy hashing | Hashes are partially reversible and leak information about the original biometric |
| Normalize raw biometric through a central service | The service has everyone's biometric data |
| Mandate dedicated standards-compliant hardware at both ends | Requires a standards body with authority to define the canonical format → central authority |

Every path terminates in either a centralized biometric service (kills privacy) or hardware requirements that exclude most users (kills accessibility).

### Step 5: Centralization violates the privacy premise

The specification's stated guarantee — "no database of users exists anywhere in the system" — is incompatible with any centralized canonicalization or matching service.

### Step 6: The spec cannot deliver all its promises

Therefore the design as written is internally inconsistent. It assumes a primitive (sensor-agnostic canonical biometric encoding) that does not exist and cannot exist without violating another of its own constraints.

---

## Why this isn't just an engineering problem

To prove "same person at time T and time T+1," a verifier must compare **the same quantity** at both points.

Producing the same quantity from noisy biometric inputs requires either:
- **Identical capture hardware** (infeasible in consumer products), or
- **A normalization step** that necessarily sees enough of the underlying biometric to produce a stable identifier — which means that step, or whoever operates it, has access to everyone's biometric data

The constraint is structural. No cryptographic construction, hashing scheme, or zero-knowledge proof system resolves it, because each of them still requires that the *input* being compared is canonical.

This is why WebAuthn / passkeys — the most widely deployed private authentication system today — **explicitly give up "one human = one identity"** as a goal. Passkeys bind to devices, not to humans. A user with three devices has three identities. Global uniqueness was sacrificed in exchange for avoiding a central biometric authority.

---

## The impossibility triangle

Any proof-of-personhood system can achieve at most two of three properties:

1. **Privacy** — no identity or correlation data collected
2. **Uniqueness** — one human maps to exactly one identity
3. **No central authority** — no single entity controls enrollment or matching

| Tradeoff | Example systems | What is sacrificed |
|---|---|---|
| Privacy + Uniqueness | Aadhaar, government digital ID, mDL with issuer | Central authority exists |
| Privacy + No central | WebAuthn, passkeys, FIDO2 | Uniqueness — per-device, not per-human |
| Uniqueness + No central | Proof of Humanity, BrightID (social-graph Sybil resistance) | Privacy leaks via the graph |

**ProofOfMe attempted all three. This is not achievable.**

---

## What *is* solvable

Several narrower problems are genuinely solvable and have deployed standards:

### Age verification (does not require uniqueness)

- **ISO/IEC 18013-5** — Mobile Driver's License standard
- **EU Digital Identity Wallet (EUDI)** — currently deploying across EU member states
- **Anonymous credentials with zero-knowledge proofs** — prove "bearer is ≥ 18" without revealing which credential, which issuer, or any other data

These are deployable today. Several US states already issue mDLs. A user can prove they're 21+ to a bar without revealing their name, exact age, address, or anything else.

### Proof of personhood (with accepted tradeoffs)

- **Government digital identity** — centralized, accepts the surveillance tradeoff transparently
- **Worldcoin** — specialized iris-scanning hardware, central hash database, politically contested
- **Social-graph systems** (Proof of Humanity, BrightID) — vulnerable to Sybil attacks at scale
- **WebAuthn/passkeys** — device-bound, not human-bound

### Bot detection (imperfect but useful)

- **Cloudflare Privacy Pass** — anonymous tokens for CAPTCHA reuse
- **Rate limiting** per phone number, email, credit card, IP
- **Behavioral reputation** systems

Each of these accepts one tradeoff from the impossibility triangle, openly.

---

## Recommendations for similar efforts

1. **Scope down to age verification.** It doesn't require uniqueness and is solvable today with anonymous credentials and trusted issuers. Existing standards (ISO 18013-5, EUDI) provide a template.

2. **Scope down to institutional trust.** A library network, university, or employer issuing credentials for internal use has a legitimate centralized trust boundary. The "central authority" exists by design and is acceptable to participants.

3. **Own the tradeoff explicitly.** A design that says "anonymous and non-transferable, but requires a central biometric enrollment authority" is honest and buildable. A design that claims to achieve all three properties is not.

4. **Be skeptical of "decentralized identity" pitches.** The hard problem is not missing engineering talent. It is a fundamental tension between information theory and the physical constraints of biometrics. Projects that claim to have solved all three properties at once should be examined carefully — they have usually hidden a trust assumption somewhere.

---

## The value of the exercise

Working through the impossibility carefully is itself useful. Few engineers can articulate **why** distributed private identity is hard. The design exercise teaches:

- Why every government identity program eventually centralizes biometrics
- Why passkeys explicitly abandoned global uniqueness as a goal
- Why "self-sovereign identity" projects that promise all three properties have hidden tradeoffs
- Why CAPTCHA-style rate limits persist despite being imperfect — they are often the honest answer

This repository is archived as a **study artifact**, not a failed project. The specification describes a system that is internally consistent but externally impossible. Understanding that distinction is the takeaway.

---

## Status

**Archived 2026-04-05.**

The specification cannot be implemented as written. Universal, private, unique personhood verification remains an open research problem. Deployable identity systems today choose which property to sacrifice and document that choice clearly. This work contributes a careful articulation of why the impossibility is structural, not technical.
