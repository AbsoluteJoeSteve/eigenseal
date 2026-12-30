# EigenSeal

**Exact mathematical verification and Ed25519-signed certificates for LCS similarity matrices and Recognition Geometry.**

EigenSeal publishes reproducible, independently verifiable **`EIGENSEAL-CERTIFICATE` (`2.1.0`)** artifacts for Longest Common Subsequence (LCS) similarity matrices — pairing exact rational invariants (factorization over $\mathbb{Q}$, Sturm real-root isolation, Sylvester inertia, and Galois/Dedekind–Jordan proof routes) with SHA-256 canonical hashing and **Ed25519** signatures.

> **Why this matters:** Standard floating-point pipelines hide two distinct obstructions in LCS similarity data:
> 1. **Geometric obstruction (`GEO`):** negative inertia ($n_- > 0$), meaning the similarity matrix is not positive semidefinite (PSD) and cannot embed into Euclidean space.
> 2. **Algebraic obstruction (`ALG`):** irreducible spectral factors with non-solvable Galois groups ($S_5, S_7, S_9$), meaning **no closed-form radical expression exists** for those eigenvalues — though exact certification via algebraic invariants and isolating intervals remains fully possible.

## Certified Reference Instances

All certificates below have `scope: INSTANCE` and are independently verifiable in polynomial time using exact rational arithmetic.

| Certificate | ID | Family | $k$ | Normalization | Inertia $(n_+, n_-, n_0)$ | Galois (wild factor) | Quadrant | Signature |
|---|---|---|---|---|---|---|---|---|
| `C5_v2.1.eseal.json` | `ESEAL-748806daefcf` | Binary Fibonacci fiber $C_5$ | 8 | Integer LCS ($S_5$) | $(7, 0, 1)$ — PSD | $S_5$ (non-solvable) | `ALG & not_GEO` | Ed25519 |
| `C6_v2.1.eseal.json` | `ESEAL-d6bb18c56e36` | Binary Fibonacci fiber $C_6$ | 13 | Integer LCS ($S_6$) | $(10, 1, 2)$ — non-PSD | $S_9$ (non-solvable) | `ALG & GEO` | Ed25519 |
| `Q5_v2.1.eseal.json` | `ESEAL-e86a2210535d` | Binary subset $Q_5 \subset C_6$ | 5 | Integer LCS | $(4, 1, 0)$ — non-PSD | $\le S_4$ (solvable) | `not_ALG & GEO` | Ed25519 |
| `G8_v2.eseal.json` | `ESEAL-cbce91aafbf8` | Ternary length-3 family $G_8$ | 8 | `LCS/length` | $(6, 2, 0)$ — non-PSD | $S_7$ (non-solvable) | `ALG & GEO` | Unsigned (v2.0.0) |

### Key Thresholds Proven for Binary Fibonacci Fibers $C_N$

- **Onset of spectral non-solvability (`N = 5`):** $S_5$ is still PSD (`n_neg = 0`) yet already carries an irreducible quintic factor with Galois group $S_5$.
- **Onset of negative inertia (`N = 6`):** $S_6$ is the first full binary fiber with a negative eigenvalue (`n_neg = 1`, witness $v^\top S_6 v = -3$, principal minor $-19$) alongside Galois group $S_9$.
- **Logical independence:** Together with $C_3$ (`not_ALG & not_GEO`) and $Q_5$ (`not_ALG & GEO`), all four combinations of algebraic and geometric obstructions occur.

## Verifying a Certificate

Each `v2.1.0` certificate is signed with Ed25519 over the canonical JSON representation (`sort_keys=True`, compact separators, ASCII, excluding `certificate_hash`, `certificate_id`, and `signature`).

- **Schema:** `EIGENSEAL-CERTIFICATE` `2.1.0`
- **Public key:** `eigenseal_v2.1_ed25519_pub.txt` (`key_id: ED25519-fa05b9093b87`)
- **Canonicalization test vector:** included inside `protocol.canonicalization_test_vector` of every `v2.1.0` JSON.

Quick check in Python (requires `cryptography`):

```python
import base64, hashlib, json
from cryptography.hazmat.primitives import serialization

pub = serialization.load_pem_public_key(open("eigenseal_v2.1_ed25519_pub.txt", "rb").read())
cert = json.load(open("C5_v2.1.eseal.json", "r", encoding="utf-8"))

ch = cert.pop("certificate_hash")
cid = cert.pop("certificate_id")
sig = cert.pop("signature")

canonical = json.dumps(cert, sort_keys=True, separators=(",", ":"), ensure_ascii=True).encode("ascii")
assert hashlib.sha256(canonical).hexdigest() == ch
assert cid == f"ESEAL-{ch[:12]}"
pub.verify(base64.b64decode(sig["signature_b64"]), canonical)
print("ACCEPTED:", cid)
