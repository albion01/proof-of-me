# ProofOfMe Protocol Specification

**Version:** 0.1.0
**Status:** Draft Specification
**License:** Apache 2.0
**Purpose:** Prove you're an adult or prove you're human - without revealing who you are

---

## Problem Statement

Current age verification methods fail in one of two ways:

1. **They don't work** - "enter your birthday" gates that anyone can click through
2. **They destroy privacy** - uploading driver's licenses, linking credit cards, or using identity services (Clear, ID.me) that harvest and store personal data

Adults should be able to prove they are adults without creating a surveillance profile.

---

## Design Principles

1. **Prove age, nothing else** - the system answers one question: "Is this person 18+?" Yes or no. That's it.
2. **No identity stored** - after enrollment, no database links a token to a person. No name, no address, no photo, no tracking ID.
3. **Biometric binding** - the token only works with the enrolled person's fingerprint. A stolen token is worthless.
4. **No cross-site correlation** - two verifications at different sites cannot be linked to the same person.
5. **Short-lived tokens** - 30-day expiration. Limits exposure window. Forces periodic renewal.
6. **Offline capable** - verification can work without phoning home to a central server.
7. **No data at rest** - the enrollment authority retains nothing after issuing the token.

---

## System Components

### 1. Enrollment Station

**Location:** Participating retail stores (convenience stores, pharmacies, post offices)

**Hardware:**
- Fingerprint reader (capacitive, FBI-certified PIV quality or equivalent)
- Token writer (NFC writer for fobs, smart card writer, or QR printer)
- Secure processing module (tamper-resistant element for key operations)

**Process:**
1. Customer requests an adult verification token
2. Clerk visually inspects government-issued photo ID - confirms date of birth shows 18+
3. Customer places finger on the reader
4. System generates a **fingerprint template** (not the fingerprint image - a one-way mathematical derivative per ISO/IEC 24745)
5. System creates a **verification token** containing:
   - Fingerprint template hash
   - Issuance timestamp
   - Expiration timestamp (issuance + 30 days)
   - Issuer signature (from the enrollment authority's private key)
   - Protocol version
   - **Nothing else**
6. Token is written to the customer's chosen medium (NFC fob, smart card, QR code)
7. Customer takes the token and leaves
8. Enrollment station **purges all data** - fingerprint template, ID information, transaction record. Nothing is retained.

**What the clerk does NOT do:**
- Record the customer's name
- Scan or photograph the ID
- Enter any identifying information into the system
- Create any record linking the token to the person

The clerk's only role is the human judgment: "Does this ID look real? Does the photo match the person? Is the date of birth 18+?"

### 2. Verification Reader (User's Device)

**Form factors:**
- USB fingerprint reader (sold at enrollment stores, ~$20)
- Laptop/phone built-in fingerprint sensor (requires a lightweight app or browser extension)
- Dedicated fob with integrated fingerprint sensor (premium option)

**How it works:**
1. Website presents an age verification challenge
2. User taps/inserts their token on the reader
3. User scans their fingerprint on the reader
4. The reader (locally, on the user's device):
   a. Reads the token data
   b. Captures the fingerprint template
   c. Compares the live fingerprint template against the token's stored template hash
   d. If match: generates a signed attestation
   e. If no match: verification fails - wrong finger, wrong person
5. The reader sends the attestation to the website
6. The website receives: `adult: true, valid: true` - nothing else

**What goes to the website:**
- A signed attestation that a valid, non-expired token was verified against a matching fingerprint
- The current timestamp (for replay prevention)
- The issuer's signature (so the site can verify the token came from a trusted authority)

**What does NOT go to the website:**
- The fingerprint template
- Any identifier from the token
- Any information about the person
- Any information that could be correlated with another verification

### 3. Trust Infrastructure - Blockchain Enrollment Authority Registry

The central question: who verifies the verifiers? A traditional answer (government agency, nonprofit, consortium) creates a single point of control, a single point of failure, and a single point of political pressure. Blockchain solves this.

**Why blockchain for the trust anchor:**

A centralized registry means one entity decides who can issue tokens. That entity can be pressured to revoke authorities for political reasons, can go offline taking the entire system down, or can be corrupted. A decentralized ledger removes all three risks.

**What goes on-chain:**
- Enrollment authority public keys (Ed25519)
- Authority status (active / revoked)
- Revocation reason and timestamp (if revoked)
- Staking deposit amount
- Authority metadata (retail chain name, geographic region - no individual store locations)

**What does NOT go on-chain:**
- Who got enrolled (no token data)
- Fingerprint templates or hashes
- Any PII whatsoever
- Individual token records
- Verification transactions

The chain is a phone book of trusted stores, not a database of users.

**How it works:**

1. **Registration** - A retailer wants to become an enrollment authority. They:
   - Generate an Ed25519 keypair
   - Submit a registration transaction with their public key
   - Stake a deposit (e.g., $10,000 in stablecoin or native token) - skin in the game
   - Existing authorities vote to approve (or governance smart contract auto-approves if criteria met)
   - Public key is published on-chain as active

2. **Token issuance** - When the authority issues a token at the store:
   - Token is signed with the authority's private key
   - No on-chain transaction. Token issuance is entirely offline.
   - The chain is not involved in enrollment at all - it's just the key directory

3. **Verification** - When a website verifies an attestation:
   - Extract the issuer_id from the attestation
   - Look up the issuer's public key on-chain (cached locally for performance)
   - Verify the signature against the on-chain public key
   - Check the authority's status is "active" (not revoked)
   - No on-chain transaction. Verification is a read-only lookup.

4. **Revocation** - If an authority is caught issuing tokens to minors:
   - Governance vote or automated detection triggers revocation
   - Authority's status set to "revoked" on-chain
   - Staking deposit slashed (partial or full, depending on severity)
   - All tokens signed by that authority immediately fail verification at any website
   - The revocation is public, permanent, and tamper-proof

5. **Key rotation** - Authorities can rotate their signing keys:
   - New key published on-chain linked to old key
   - Old key remains valid for existing tokens until they expire (30 days max)
   - Smooth transition, no service interruption

**Smart contract structure:**

```
AuthorityRegistry {
    // State
    authorities: mapping(issuer_id => Authority)
    governance: address[]

    struct Authority {
        public_key:     bytes[32]    // Ed25519 public key
        status:         enum         // active | revoked | pending
        staked:         uint256      // deposit amount
        registered_at:  uint256      // block timestamp
        revoked_at:     uint256      // 0 if active
        revoke_reason:  string       // empty if active
        metadata:       string       // retailer name, region
    }

    // Functions
    register(public_key, metadata) payable  // stake required
    revoke(issuer_id, reason)               // governance only
    rotate_key(old_id, new_public_key)      // authority only
    lookup(issuer_id) view returns Authority
    is_active(issuer_id) view returns bool
}
```

**Chain selection for PoC:**
- Ethereum L2 (Arbitrum, Base, Optimism) - low gas, high security, EVM compatible
- Or a purpose-built chain if scale demands it
- For PoC: local Hardhat/Anvil testnet

**Caching for performance:**
- Websites don't query the chain on every verification
- Local cache of authority public keys, refreshed every hour (or on cache miss)
- Cache invalidation on revocation events (subscribe to chain events)
- Offline verification possible with cached keys - no chain access needed per transaction

**Governance models:**

| Model | Pros | Cons |
|-------|------|------|
| DAO (token holders vote) | Fully decentralized | Voter apathy, plutocracy risk |
| Multisig (council of authorities) | Fast decisions, accountable | Semi-centralized |
| Automatic (meet criteria = approved) | No gatekeeping, permissionless | Harder to enforce quality |
| Hybrid (auto-approve + council revoke) | Low barrier to entry, fast revocation | Complexity |

**Recommended for PoC:** Multisig with 3-of-5 threshold. Simple to implement. Migrate to DAO governance at scale.

**Certificate chain (updated):**
- Blockchain smart contract is the root of trust (replaces a central CA)
- On-chain authorities sign tokens
- Tokens produce attestations
- Websites verify attestations against on-chain public keys
- No single entity controls the root

---

## Token Structure

```
Token {
    version:            uint8       // Protocol version (1)
    issued_at:          uint32      // Unix timestamp of issuance
    expires_at:         uint32      // Unix timestamp of expiration (issued_at + 30 days)
    template_hash:      bytes[32]   // SHA-256 of the fuzzy fingerprint template
    template_params:    bytes[16]   // Parameters for fuzzy matching threshold
    issuer_id:          bytes[4]    // Short issuer identifier (not traceable to a specific store location)
    signature:          bytes[64]   // Ed25519 signature over all above fields by the issuer's private key
}
```

**Total size:** ~148 bytes - fits in an NFC tag, a QR code, or a smart card.

**What's NOT in the token:**
- No serial number
- No customer identifier
- No location of issuance
- No transaction ID
- No name, DOB, address, or any PII
- No counter or sequence number that could be used for tracking

---

## Verification Protocol

### Online Verification (Website)

```
1. Website -> User:     challenge = random_nonce(32 bytes)
2. User -> Reader:      tap token + scan finger
3. Reader (local):
   a. Read token fields
   b. Check expires_at > current_time    (not expired)
   c. Capture live fingerprint template
   d. Fuzzy-match live template against token's template_hash
   e. If no match: FAIL - return error to user
   f. If match:
      attestation = sign(
          challenge || current_timestamp || "adult:true",
          derived_key(token)
      )
4. Reader -> Website:   attestation + current_timestamp
5. Website:
   a. Verify attestation signature against known issuer public keys
   b. Verify current_timestamp within 30-second window
   c. Verify challenge matches what was sent
   d. Grant access
```

**Replay prevention:**
- The challenge nonce is random and single-use
- The timestamp must be within a 30-second window
- The same attestation cannot be reused because the challenge changes every time

### Offline Verification (Physical Location)

For bars, dispensaries, or other physical locations:
1. Customer taps token on the venue's reader
2. Customer scans fingerprint
3. Reader verifies locally: token valid + fingerprint matches + not expired
4. Green light / red light - no network needed
5. No record kept

---

## Renewal Process

### First-Time Enrollment
- Show government ID to clerk
- Scan fingerprint
- Receive token
- ~2 minutes

### Renewal (Token Not Yet Expired)
- Walk into any participating store
- "I need to renew"
- Scan fingerprint + tap old token
- System verifies fingerprint matches old token (proves you're the same person)
- New token issued with fresh 30-day expiration
- **No ID needed** - the fingerprint + valid old token is proof of prior enrollment
- Old token invalidated (or just allowed to expire)
- ~60 seconds

### Re-Enrollment (Token Expired)
- Same as first-time: show ID + scan fingerprint
- Necessary if you let the token lapse past 30 days

---

## Biometric Security

### Fingerprint Template Protection

The system never stores or transmits an actual fingerprint image. It uses a **cancelable biometric template** per ISO/IEC 24745:

1. Raw fingerprint image is captured
2. Feature extraction produces a template (minutiae points, ridge patterns)
3. Template is transformed using a one-way function with random parameters
4. Only the transformed template hash is stored in the token
5. The raw image and original template are immediately discarded

**Properties:**
- The template hash cannot be reversed to reconstruct the fingerprint
- Two enrollments of the same finger produce different template hashes (different random parameters each time)
- The fuzzy matching allows for slight variations in finger placement while maintaining security
- If a token is compromised, the template hash is useless - it can't be used to create a fake fingerprint

### Anti-Spoofing

The fingerprint reader must include liveness detection:
- Capacitive sensing (detects electrical properties of live skin)
- Pulse detection
- Temperature sensing
- Rejects silicone, gelatin, or printed fingerprints

---

## Privacy Analysis

### What the enrollment store knows:
- At enrollment time: a person showed valid ID proving 18+ and scanned a fingerprint
- After enrollment: **nothing** - all data purged. No record of who got a token.
- They cannot later identify who they enrolled
- They cannot be subpoenaed for enrollment records because no records exist

### What the website knows:
- A valid, non-expired token was verified against a matching fingerprint
- The token was issued by a trusted enrollment authority
- **Nothing else** - no name, no age, no gender, no location, no history

### What can be correlated:
- **Nothing.** Each verification produces a unique attestation derived from a random challenge. Two verifications at the same site look different. Two verifications at different sites look different. There is no persistent identifier.

### What happens if the token is stolen:
- Useless without the enrolled fingerprint
- Expires in 30 days maximum
- No identity information to extract from it

### What happens if the reader is compromised:
- The reader only sees the fingerprint template during the moment of verification
- A compromised reader could capture the template but it's a transformed hash, not a raw fingerprint
- The template alone cannot be used to impersonate (needs the physical token too)

### What happens if the enrollment authority is compromised:
- No enrollment records exist to steal (purged at enrollment time)
- The authority's signing key could be used to forge tokens, but each forged token would still require a real fingerprint to use
- Compromised key: revoke the authority's certificate, all tokens signed by that key become invalid at next verification

---

## Threat Model

| Threat | Mitigation |
|--------|-----------|
| Minor uses fake ID at enrollment | Clerk visual inspection - same as buying alcohol |
| Adult gives token to minor | Token requires adult's fingerprint - minor can't use it |
| Stolen token | Useless without fingerprint. Expires in 30 days. |
| Replay attack | Challenge-response with timestamp. Each verification is unique. |
| Website tracks users across visits | No persistent identifier. Each attestation is different. |
| Government subpoena for records | No records exist to produce. Enrollment data purged. |
| Database breach at enrollment authority | No database of enrollees exists. Only the authority's signing keys (which can be rotated). |
| Fingerprint spoofing | Liveness detection in reader hardware. |
| Man-in-the-middle on verification | Challenge-response is cryptographically signed. MITM can't forge attestation. |
| Enrollment authority issues tokens to minors | Audit via mystery shoppers. Revoke authority certification for violations. |

---

## Token Medium Options

| Medium | Cost | Durability | Convenience | Notes |
|--------|------|-----------|-------------|-------|
| **QR code on card stock** | **~$0.10** | Low | Scan with camera | **Accessibility default.** Free or near-free. Works at public terminals. |
| NFC fob (keychain) | ~$2 | High | Tap on reader | Best for personal reader owners. Waterproof. Durable. |
| NFC card (credit card size) | ~$1 | Medium | Tap on reader | Fits in wallet |
| Smart card (contact) | ~$5 | High | Insert in reader | Most secure. Requires card reader. |
| Phone app (secure enclave) | Free | N/A | Most convenient | Tracking risk via app store. Privacy trade-off. |

**Recommended defaults:**
- **QR card** for accessibility - anyone can get one regardless of income. Printed at enrollment for free or pennies.
- **NFC fob** for convenience - for users who own a personal USB reader.

Both contain the same 148-byte token. The medium is just the carrier.

---

## Accessibility: Public Terminal Verification

Not everyone owns a computer or can afford a USB reader. The system must work for anyone with a QR card and a finger.

### Public Terminal Model

Libraries, community centers, government offices, and retail locations can provide **verification terminals** - a computer with a fingerprint reader and a camera (for QR scanning). The user brings nothing but their QR card and their finger.

**Hardware per terminal:**
- Any computer with a browser (library PCs already exist)
- USB fingerprint reader (~$30, one-time cost for the facility)
- Webcam or dedicated QR scanner (most library PCs already have webcams)

**The flow:**

1. User sits down at a library computer
2. Website requires age or human verification
3. User holds their QR card up to the webcam
4. Terminal reads the token from the QR code
5. User places finger on the terminal's fingerprint reader
6. Terminal verifies fingerprint matches the token locally
7. Terminal sends signed attestation to the website
8. User is verified for that session

**What the library provides:**
- A fingerprint reader plugged into public PCs (or a shared kiosk)
- No special software beyond a browser extension or the JS SDK
- No user data stored on the terminal - verification happens in memory

**What the library does NOT do:**
- Store fingerprints
- Log who verified
- Track which sites users visit
- Keep any record of the verification

The fingerprint reader at the terminal replaces the personal USB reader. The QR card replaces the NFC fob. The same protocol runs unchanged - only the input method differs.

### Cost to the User

| What they need | Cost |
|---------------|------|
| QR card from enrollment | Free (printed at store) or $0.10 |
| Personal reader | Not needed if using public terminals |
| Computer | Not needed if using public terminals |
| Phone | Not needed |
| Internet at home | Not needed |

**Total cost to verify at a public terminal: $0**

The only expense is the enrollment fee ($5-10), and even that could be subsidized for low-income users through library programs or government grants.

### QR Card Design

The QR card is a standard card-stock card (credit card size or smaller):

**Front:**
```
┌─────────────────────────────┐
│                             │
│     ┌───────────┐           │
│     │ QR CODE   │  ProofOfMe│
│     │ (148 byte │  ─────── │
│     │  token)   │  Verified │
│     └───────────┘           │
│                             │
│  Expires: 2026-05-02        │
│                             │
└─────────────────────────────┘
```

**Back:**
```
┌─────────────────────────────┐
│                             │
│  This card verifies your    │
│  age or identity without    │
│  revealing who you are.     │
│                             │
│  To use: scan QR + scan     │
│  your fingerprint at any    │
│  verification terminal.     │
│                             │
│  Lost? Get a new one at     │
│  any enrollment location.   │
│  This card is useless       │
│  without your fingerprint.  │
│                             │
└─────────────────────────────┘
```

No name on the card. No ID number. No barcode that links to a database. Just the QR code (which is the encrypted token) and an expiration date.

### Lamination Option

For $0.50 more, the card can be laminated at enrollment. Protects against water damage - the primary weakness of paper QR codes. A laminated QR card in a wallet is nearly as durable as an NFC card at a fraction of the cost.

---

## Revenue Model

| Revenue Source | Who Pays | Amount |
|---------------|----------|--------|
| Enrollment fee | Consumer | $5-10 per enrollment/renewal |
| Verification API | Website | $0.01-0.05 per verification |
| Reader hardware | Consumer | $15-25 one-time |
| Enrollment station licensing | Retail partner | Monthly fee or per-enrollment cut |

The consumer pays less than a pack of cigarettes to prove their age for 30 days without surrendering their identity.

---

## Legal Considerations

- **COPPA** - Children's Online Privacy Protection Act. This system helps sites comply without collecting children's data (because it collects nobody's data).
- **State age verification laws** - Louisiana, Utah, Virginia, Texas, and others now require age verification for certain sites. This system complies without the privacy violations those laws currently enable.
- **GDPR/CCPA** - No personal data collected, stored, or transmitted. Minimal compliance burden.
- **Biometric privacy laws** (Illinois BIPA, Texas CUBI) - fingerprint template is processed locally on user's device, never transmitted. Enrollment station purges immediately. No biometric data retained by any party.

---

## What This Replaces

| Current Method | Problem | This System |
|----------------|---------|-------------|
| "Enter your birthday" | Useless. Anyone clicks through. | Real biometric verification. |
| Upload driver's license | Creates a database of who visits adult sites. | No identity collected. |
| Credit card gate | Links purchases to identity. Excludes people without cards. | Anonymous. Cash payment at enrollment. |
| ID.me / Clear | Surveillance companies monetize your identity. | No identity to monetize. |
| Do nothing | Minors access restricted content. | Actual verification with adult cooperation. |

---

## Open Questions

1. ~~**Who runs the trust authority?**~~ **ANSWERED** - Blockchain-based enrollment authority registry. No single entity controls the root of trust. Decentralized governance via multisig (PoC) migrating to DAO (production).
2. **International interoperability?** Can a token issued in the US work in the EU? The blockchain registry is global by nature - any authority registered on-chain is trusted worldwide. Need protocol standardization for token format across jurisdictions.
3. **Accessibility?** What about people without fingerprints (injury, medical condition)? Alternative biometric (palm vein, iris) or non-biometric fallback needed.
4. **Cost of reader adoption?** Websites need to integrate. Browser extension or WebAuthn integration could reduce friction.
5. **Retail partner adoption?** Need a chain willing to pilot. Convenience stores (7-Eleven, Walgreens) are natural fits - they already check IDs. Blockchain staking model incentivizes participation.
6. **Patent landscape?** Need freedom-to-operate analysis on biometric template protection and zero-knowledge age verification.
7. **Chain selection?** Ethereum L2 (Arbitrum, Base, Optimism) for low gas + high security. Or purpose-built chain at scale. PoC on local testnet.
8. **Governance transition?** When to move from multisig to full DAO governance? Likely after 50+ enrolled authorities.

---

## Implementation Phases

### Phase 1 - Proof of Concept
- Build enrollment station prototype (Raspberry Pi + fingerprint reader + NFC writer)
- Build verification reader prototype (USB fingerprint + NFC reader)
- Implement token format and crypto
- Deploy AuthorityRegistry smart contract on local testnet
- Demonstrate end-to-end flow including on-chain authority verification

### Phase 2 - Pilot
- Deploy smart contract to Ethereum L2 testnet (Arbitrum Sepolia or Base Sepolia)
- Partner with one retail chain in one state
- Partner with 2-3 willing websites
- Register pilot authorities on-chain with staking
- 1,000 user pilot
- Measure: enrollment time, verification success rate, user satisfaction, security incidents

### Phase 3 - Scale
- Deploy smart contract to L2 mainnet
- Establish initial governance council (multisig)
- Open enrollment authority registration to multiple retail partners
- Publish verification API, browser extension, and on-chain key cache SDK
- Lobby for legislative recognition as a compliant age verification method

### Phase 4 - Decentralize
- Migrate governance from multisig to DAO
- Launch governance token (if applicable)
- Authority self-registration with automated criteria checking
- Cross-chain bridges for multi-chain authority registry (if needed)

---

## Extended Use Case: Proof of Humanity

The age verification architecture solves a bigger problem than age gates. The same system can prove "I am a human" without proving "I am this specific human."

### The Problem

AI agents are indistinguishable from humans online. Anonymous platforms face an impossible choice:
- Deanonymize users to prove they're human (destroys the platform's purpose)
- Do nothing and let bot armies manipulate discourse
- Use CAPTCHAs that AI now solves better than humans

### The Solution

Same architecture, different claim. The token doesn't say "I am 18+" - it says "I am a unique human."

| Component | Age Verification | Proof of Humanity |
|-----------|-----------------|-------------------|
| Claim | "I am 18+" | "I am a unique human" |
| Enrollment | Show ID + fingerprint | Show ID + fingerprint (any valid ID, any age) |
| Token binding | Fingerprint | Fingerprint |
| Uniqueness | One token per fingerprint | One token per fingerprint |
| Token lifetime | 30 days | 30 days |
| Privacy | No identity revealed | No identity revealed |
| Trust anchor | Blockchain registry | Same blockchain registry |

The fingerprint binding is the key. Each human has a unique fingerprint template hash. The system prevents one human from obtaining multiple active tokens because the fuzzy match would detect the same finger enrolling twice at any enrollment station.

### What Platforms Get

- **"Human verified" badge** - this account is operated by a verified unique human
- **One human, one account** - bot armies can't get verified (no fingers)
- **No PII** - the platform doesn't learn who the human is
- **Anonymity preserved** - you're anonymous AND verified human
- **Agent labeling** - accounts without human verification can be labeled or segregated

### What Changes vs Age Verification

Almost nothing. The enrollment process drops the age check:

1. Show any valid government ID (proves you're a real person, not that you're 18+)
2. Scan fingerprint
3. Get token

The token format adds one field:

```
Token {
    version:            uint8
    claim_type:         uint8       // 1 = adult, 2 = human
    issued_at:          uint32
    expires_at:         uint32
    template_hash:      bytes[32]
    template_params:    bytes[16]
    issuer_id:          bytes[4]
    signature:          bytes[64]
}
```

One extra byte. The rest of the system - enrollment stations, verification readers, JS SDK, blockchain trust anchor - works unchanged. A single enrollment can issue both claim types simultaneously if the person is 18+.

### The Agent Accountability Angle

Flip the model for AI agents. Instead of humans proving they're human, agents should be required to declare they're agents:

- **Humans** get privacy-preserving proof of humanity tokens
- **Agents** get mandatory identification attestations (like APS but for the public internet)
- **Platforms** require one or the other - verified human OR declared agent
- **Undeclared agents** pretending to be human are the only category that gets blocked

This creates a clean separation:
- Humans: anonymous but verified as human
- Agents: identified but allowed to participate openly
- Bad actors: neither verified nor declared - blocked

### Anti-Duplication

The system must prevent one human from getting multiple tokens to run multiple "human-verified" accounts:

1. **At enrollment** - the enrollment station checks the fingerprint against recently issued tokens (within the 30-day window). If a match is found, renewal is offered instead of new enrollment.
2. **Cross-station** - enrollment stations don't share data (privacy). But the token itself prevents duplication: if a person tries to enroll at a different store, they'd get a new token, but the old one is still valid. However, when the platform verifies, the fingerprint template hash produces a consistent (though privacy-preserving) signal that can detect if two accounts share the same underlying biometric.
3. **Practical limit** - the 30-day expiration means at most a person could have tokens from multiple stores, but using any of them requires their live fingerprint. One human at a keyboard can only verify one session at a time.

For most platforms, "one human at a keyboard at a time" is sufficient. A human can't simultaneously manipulate a forum from 50 accounts if each one requires a live fingerprint scan per session.

### Use Cases Beyond Social Media

| Platform Type | Human Verification Solves |
|--------------|--------------------------|
| Social media | Bot armies, astroturfing, fake engagement |
| Dating apps | Catfishing, AI-generated profiles |
| Forums / Reddit | Brigading, vote manipulation |
| Marketplaces | Fake reviews, shill bidding |
| Gaming | Cheating, aimbots (if hardware-bound) |
| Voting / polling | Ballot stuffing, opinion manipulation |
| Journalism comments | Coordinated narrative campaigns |
| Government feedback | Fake public comments on regulations |

### The Bigger Picture

The internet is losing the ability to distinguish human discourse from machine-generated content. Deanonymization is the wrong answer - it creates surveillance and chills free speech. Proof of humanity through biometric-bound, privacy-preserving tokens is the right answer. You prove you're real without proving who you are.

The burden belongs on the bot, not the person. Require agents to identify themselves. Give humans a way to prove they're human without surrendering their identity. The technology for both already exists - it just needs to be assembled.

---

*This system exists because adults deserve privacy, children deserve protection, and humans deserve to know they're talking to other humans. None of these things are in conflict.*
