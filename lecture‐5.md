# Cryptography

## Lecture Topics Covered

1. Cryptographic primitives and their purposes
2. Cryptographic hash functions
3. Password storage and hashing
4. Random numbers and secure key generation
5. Symmetric and asymmetric encryption
6. Diffie-Hellman key exchange
7. Certificates and the chain of trust
8. Key management and lifecycle

---

## 1. Cryptographic Primitives

Different cryptographic tools solve different security problems.

| Primitive | Main Purpose | Requires |
|---|---|---|
| Hash | Integrity | No secret key |
| Symmetric encryption | Confidentiality | Shared secret key |
| Asymmetric encryption | Confidentiality | Public/private key pair |
| MAC (HMAC) | Integrity and authenticity | Shared secret key |
| Digital signature | Integrity, authenticity, non-repudiation | Private/public key pair |
| Key agreement | Establish a shared secret | Public/private key material |

**Important:** Choosing the wrong cryptographic tool can make a system insecure even if the mathematics is correct.

## 2. Cryptographic Hash Functions

A hash function converts input data into a fixed-size digest.

Properties:
- **Deterministic:** Same input always produces the same hash.
- **One-way:** Difficult to recover the original input from its hash.
- **Avalanche effect:** A tiny input change produces a very different hash.
- **Fixed size:** Output length stays the same regardless of input size.

### Three Important Security Properties

| Property | Meaning |
|---|---|
| Preimage resistance | Given a hash, difficult to find an input that produces it |
| Second-preimage resistance | Given an input, difficult to find another input with the same hash |
| Collision resistance | Difficult to find any two different inputs with the same hash |

These properties are independent.

**Examples:**
- Attacker has a password hash and wants the password → preimage attack.
- Attacker wants a different document matching an already signed document → second-preimage attack.
- Attacker creates two documents with the same hash before one is signed → collision attack.

### When is a Hash Broken?

A hash is considered broken when one of its required security properties is no longer reliable.

Examples:
- **MD5:** Collision attacks have been demonstrated.
- **SHA-1:** Google and CWI demonstrated a practical collision in 2017 (`SHAttered`).

A hash provides integrity checking, but **does not provide secrecy or authenticity by itself**.

An attacker can replace both a message and its ordinary hash.

---

## 3. Password Storage

A server should never store passwords in plaintext.

Instead, it stores a password hash and compares it with the hash calculated during login.

### Why Not Use a Normal Hash?

General-purpose hashes such as SHA-256 are designed to be fast.

This helps attackers because they can test billions of password guesses offline after stealing a password database.

Password hashing functions are deliberately expensive.

### Password Hashing Algorithms

| Algorithm | Description |
|---|---|
| Argon2id | Memory-hard; preferred choice |
| scrypt | Memory-hard password hashing |
| bcrypt | Established password hashing algorithm |
| PBKDF2 | Uses repeated iterations to increase cost |

**Work factor:** A configurable cost that determines how expensive password hashing is. It should be increased as hardware becomes faster.

### Salt vs. Pepper vs. Nonce

| Term | Purpose | Secret? | Storage |
|---|---|---|---|
| Salt | Prevents precomputed attacks against password hashes | No | With password hash |
| Pepper | Adds an additional secret to password hashing | Yes | Separate secure storage |
| Nonce | Ensures a value is used only once in a protocol or operation | Usually no | Depends on protocol |

**Salt:**
- Unique random value for each user.
- Stored alongside the password hash.
- Prevents attackers from using one precomputed rainbow table against everyone.
- Does not prevent password guessing.

**Pepper:**
- Secret value shared by the system.
- Stored separately from the password database.
- Makes a stolen database less useful without access to the pepper.

**Nonce:**
- A number used once.
- Helps prevent replay attacks in protocols.
- Reusing a nonce in some digital signature algorithms can expose the private key.

### Password Storage Flow

1. User creates an account.
2. Server generates a unique random salt.
3. Server retrieves the pepper from secure storage.
4. Server calculates a password hash using Argon2id.
5. Database stores the username, salt and hash.
6. Pepper remains outside the database.

---

## 4. Random Numbers and Secure Key Generation

Cryptography depends on unpredictable random values.

Examples:
- Password salts.
- Encryption keys.
- Private keys.
- Nonces.

### PRNG vs. CSPRNG

| Type | Meaning | Security |
|---|---|---|
| PRNG | Pseudo-Random Number Generator | Output can be predictable if internal state is known |
| CSPRNG | Cryptographically Secure PRNG | Designed to make future output unpredictable, even if past output is known |

Cryptographic keys must be generated using a **CSPRNG**.

### Where Does Randomness Come From?

Operating systems collect entropy from unpredictable physical events, such as:
- Interrupt timings.
- Keyboard activity.
- Disk latency.
