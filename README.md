# ProofOfMe

> **Status: Archived as a study artifact (2026-04-05).** The specification below cannot be implemented as written — see [POSTMORTEM.md](POSTMORTEM.md) for the full analysis of why, and what *is* solvable in this problem space. The design is preserved here because the reasoning may be useful to others working on private identity systems.

---

**Prove you're an adult. Prove you're human. Prove nothing else.**

ProofOfMe is an open protocol for privacy-preserving identity verification. It answers two questions - "Is this person 18+?" and "Is this a real human?" - without collecting, storing, or transmitting any personal information.

---

## The Problem

Age verification on the internet is broken. The options are:

- **"Enter your birthday"** - useless, anyone clicks through
- **Upload your driver's license** - creates a surveillance database of who visits which sites
- **Credit card gates** - links your purchases to your identity
- **ID.me / Clear** - surveillance companies that monetize your data

Meanwhile, AI agents are flooding anonymous platforms. You can't tell humans from bots, and the proposed solutions (deanonymization, phone verification) destroy the privacy that makes those platforms valuable.

## The Solution

Walk into a store. Show your ID. Scan your fingerprint. Get a token.

The token proves one thing - "this fingerprint belongs to a verified adult" or "this fingerprint belongs to a verified human." It contains no name, no address, no date of birth, no tracking identifier. It expires in 30 days.

To use it: tap the token, scan your finger. The website gets a yes or no. Nothing else crosses the wire.

---

## How It Works

```
┌─────────────┐     ┌──────────────┐     ┌─────────────┐
│  Enrollment  │     │  User Device │     │   Website   │
│   Station    │     │  (USB Reader)│     │  (JS SDK)   │
│              │     │              │     │             │
│ ID + Finger  │────>│ Token (NFC)  │     │             │
│ = Token      │     │ Token+Finger │────>│ "Yes, adult" │
│ Purge all    │     │ = Attestation│     │ Grant access │
└─────────────┘     └──────────────┘     └─────────────┘
         │                                       │
         │         ┌──────────────┐              │
         └────────>│  Blockchain  │<─────────────┘
                   │  (Trust Only)│
                   │              │
                   │ Who can issue│
                   │ tokens? That │
                   │ list. Nothing│
                   │ else.        │
                   └──────────────┘
```

### Enrollment (at a store, ~2 minutes)

1. Clerk checks your government-issued ID
2. You scan your fingerprint
3. System generates a one-way fingerprint template hash (not the fingerprint itself)
4. System creates a signed token: template hash + expiration + issuer signature
5. Token written to an NFC fob
6. **All data purged** - the store retains nothing

### Verification (at a website, ~5 seconds)

1. Website says "verify your age" (or "verify you're human")
2. You tap your token on a USB reader and scan your finger
3. Reader locally confirms fingerprint matches the token
4. Reader sends a signed attestation to the website: "yes, verified"
5. Website gets: `{adult: true}` or `{human: true}` - nothing else

### Trust (on the blockchain)

Who is authorized to issue tokens? That question is answered by a smart contract:

- Enrollment authorities register on-chain with a staking deposit
- Their public keys are published for anyone to verify token signatures
- If an authority violates (issues tokens to minors), their stake is slashed and key revoked
- No single entity controls the registry - it's decentralized

The blockchain stores a phone book of trusted stores. It does not store who got tokens, fingerprint data, or any personal information.

---

## What Gets Stored Where

| Location | What's Stored | What's NOT Stored |
|----------|--------------|-------------------|
| Enrollment station | Nothing (purged after enrollment) | Name, DOB, address, fingerprint image |
| The token | Template hash, expiry, issuer signature | Name, DOB, address, fingerprint image |
| The website | Nothing (receives yes/no only) | Name, DOB, template hash, fingerprint |
| The blockchain | Enrollment authority public keys | User data of any kind |
| The USB reader | Nothing (processes in memory only) | Fingerprint image, token data |

**No database of users exists anywhere in the system.**

---

## Two Claim Types, One System

| | Age Verification | Proof of Humanity |
|---|---|---|
| **Claim** | "I am 18+" | "I am a unique human" |
| **Enrollment** | Show ID proving 18+ | Show any valid ID |
| **Use case** | Adult content, alcohol/cannabis sales | Bot detection, anonymous platforms |
| **Uniqueness** | One token per fingerprint | One token per fingerprint |
| **Privacy** | No identity revealed | No identity revealed |

Same enrollment stations. Same readers. Same SDK. Same blockchain. One extra byte in the token distinguishes the claim type.

---

## Key Properties

- **Anonymous** - no identity collected, stored, or transmitted at any point
- **Biometric-bound** - token is worthless without the enrolled fingerprint
- **Short-lived** - 30-day expiration limits exposure from loss or theft
- **Offline-capable** - verification works without an internet connection
- **Decentralized** - blockchain trust anchor with no single point of control
- **Uncorrelatable** - two verifications at different sites cannot be linked
- **Open protocol** - anyone can build enrollment stations, readers, or integrations
- **Accessible** - works with a free QR card at any public terminal, no personal device needed

---

## Accessibility: No Computer Required

Not everyone owns a computer or can afford a USB reader. ProofOfMe works for anyone.

**At enrollment:** choose a QR card (free, printed on card stock) instead of an NFC fob.

**At a library or public terminal:**

1. Website requires verification
2. Hold your QR card up to the webcam
3. Place your finger on the terminal's fingerprint reader
4. Verified. No personal device needed.

**Cost to the user:**

| What you need | Cost |
|---------------|------|
| QR card from enrollment | Free |
| Personal reader | Not needed at public terminals |
| Computer | Not needed at public terminals |
| Phone | Not needed |

Libraries, community centers, and government offices add a $30 USB fingerprint reader to their public PCs. That's it. Same protocol, same privacy, zero cost to the user.

---

## For Website Developers

```html
<script src="https://cdn.proofofme.org/v1/verify.js"></script>

<button onclick="ProofOfMe.verify({claim: 'adult'}, onSuccess, onFail)">
    Verify Age
</button>

<button onclick="ProofOfMe.verify({claim: 'human'}, onSuccess, onFail)">
    Verify Human
</button>
```

The SDK handles everything - NFC reader, QR camera, fingerprint reader communication, challenge-response protocol, and attestation validation. Works with personal USB readers or public terminal hardware. Your site receives a verified yes or no.

---

## Token Format

148 bytes. Fits in an NFC tag.

```
Token {
    version:          uint8       // Protocol version
    claim_type:       uint8       // 1 = adult, 2 = human
    issued_at:        uint32      // Unix timestamp
    expires_at:       uint32      // issued_at + 30 days
    template_hash:    bytes[32]   // SHA-256 of fingerprint template
    template_params:  bytes[16]   // Fuzzy matching parameters
    issuer_id:        bytes[4]    // Enrollment authority identifier
    signature:        bytes[64]   // Ed25519 signature
}
```

No serial number. No customer ID. No location. No PII.

---

## Verification Protocol

```
Website  -->  Reader:   challenge (random 32 bytes)
Reader:                 read token + scan finger
                        verify fingerprint matches template_hash
                        sign(challenge + timestamp + claim)
Reader   -->  Website:  attestation + timestamp
Website:                verify signature against on-chain issuer key
                        verify timestamp within 30-second window
                        grant access
```

---

## Smart Contract

```solidity
contract AuthorityRegistry {
    struct Authority {
        bytes32 publicKey;
        Status  status;        // Active, Revoked
        uint256 stakedAmount;
        uint256 registeredAt;
        string  metadata;      // Retailer name, region
    }

    mapping(bytes4 => Authority) public authorities;

    function register(bytes32 publicKey, string metadata) external payable;
    function revoke(bytes4 issuerId, string reason) external;  // governance
    function rotateKey(bytes4 issuerId, bytes32 newKey) external;
    function isActive(bytes4 issuerId) external view returns (bool);
}
```

The contract is a directory of trusted enrollment authorities. It contains no user data.

---

## What This Replaces

| Current Method | Problem | ProofOfMe |
|---|---|---|
| "Enter your birthday" | Useless | Real biometric verification |
| Upload driver's license | Surveillance database | No identity collected |
| Credit card gate | Links purchases to identity | Anonymous, cash enrollment |
| ID.me / Clear | Monetizes your identity | No identity to monetize |
| CAPTCHAs | AI solves them now | Biometric proof, no AI bypass |
| Phone verification | Trackable, excludes people | No phone number needed |
| Do nothing | Minors access restricted content, bots flood platforms | Real verification with real privacy |

---

## Project Status

**Current: Specification complete. Proof of concept in planning.**

See [SPEC.md](SPEC.md) for the full technical specification including:
- Enrollment station design
- Fingerprint template protection (ISO/IEC 24745)
- Verification protocol with replay prevention
- Blockchain trust anchor architecture
- Smart contract structure
- Privacy analysis and threat model
- Revenue model
- Legal considerations
- Proof of Humanity extended use case
- Implementation phases

---

## Contributing

This is an open protocol. Contributions welcome:

- **Cryptographers** - review the token format, attestation protocol, and template protection
- **Hardware engineers** - design the combined NFC + fingerprint USB reader
- **Smart contract developers** - implement and audit the AuthorityRegistry
- **Web developers** - build the JS SDK and browser integrations
- **Privacy advocates** - review the privacy model and identify weaknesses
- **Legislators** - help draft model legislation recognizing this as a compliant age verification method

---

## FAQ

**Q: What if I lose my token?**
A: It's useless without your fingerprint. Get a new one at any enrollment station. The old one expires in 30 days anyway.

**Q: Can someone clone my fingerprint?**
A: The reader requires liveness detection (capacitive sensing, pulse, temperature). Silicone, gelatin, and printed fingerprints are rejected.

**Q: What if a store issues tokens to minors?**
A: Their staking deposit is slashed and their signing key is revoked on-chain. All tokens they issued immediately fail verification everywhere.

**Q: Can the government track who uses this?**
A: No. There is no database of users. The enrollment station purges all data. The token contains no PII. The blockchain stores only which stores are authorized, not who they enrolled.

**Q: Why not just use phone verification?**
A: Phone numbers are trackable, linkable, and not everyone has one. ProofOfMe requires no phone, no email, no account. Just a finger and a fob.

**Q: Why a physical enrollment at a store?**
A: Same reason you buy alcohol at a store - a human clerk makes the judgment call on your ID. Remote enrollment can't reliably verify a physical ID against the person holding it. The in-person step is the security foundation.

**Q: Why 30 days?**
A: Short enough that loss/theft is low risk. Long enough to be practical. Forces periodic renewal which keeps verification fresh and limits long-term exposure.

**Q: What about people without fingerprints?**
A: Alternative biometrics (palm vein, iris) can be supported as additional template types. The protocol is biometric-agnostic - the template_hash field works with any biometric modality.

**Q: What if I can't afford a computer or reader?**
A: Get a free QR card at enrollment. Use it at any public terminal - library, community center, government office. The terminal has the fingerprint reader. You bring nothing but the card and your finger. Total cost: $0.

**Q: Can I use both QR and NFC?**
A: Yes. Both contain the same 148-byte token. You can get a QR card for public terminals and an NFC fob for your home reader. Same fingerprint, same verification.

---

## License

Apache License 2.0

---

*Adults deserve privacy. Children deserve protection. Humans deserve to know they're talking to other humans. Everyone deserves access regardless of income. None of these things are in conflict.*
