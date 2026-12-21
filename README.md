# JWT (`hirsel.ai/jwt@1`)

`hirsel.ai/jwt@1` is a strict, zero-authority Hirsel library implementing:

* **RFC 7515** JSON Web Signature (JWS) Compact Serialization (`jws`)
* **RFC 7519** JSON Web Token (JWT) verification, signing, and registered claims (`jwt`, `claims`)
* **RFC 7517** JSON Web Key (JWK) & JWK Set (JWKS) parsing, lookup, and filtering (`jwk`)
* **RFC 7638** & **RFC 8037** Canonical JWK JSON and SHA-256 JWK Thumbprints (`jwk`)

It depends only on `std@1` with **zero authority** (`authority: []`): no ambient
`Clock`, no `Net`, no `Secret`, and no `Random` grants are required. Callers
supply explicit `now_unix_secs` timestamps for deterministic validation.

## Quick start

Bind the package with `hirsel add hirsel.ai/jwt@1 --as jwt_pkg`.

```hirsel
fn verify_bearer(token: String, jwks_json: String, now_secs: u64) -> Result[jwt.Jwt, jwk.Error] {
    let keys = jwk.parse_public_jwks(jwks_json)?
    let opts = claims.with_aud(
        claims.with_iss(claims.options(jwk.EdDsa, now_secs), "https://auth.example"),
        "my-service",
    )
    jwt.verify_public_set(token, opts, keys)
}
```

## Supported algorithms

Every algorithm variant in `jwk.Alg` is explicitly allow-listed via `jwk.Allow`;
`"alg": "none"` is unrepresentable and always rejected with `UnsupportedAlg`.

| `jwk.Alg` | JWS `"alg"` | Key family | Verify | Sign |
|---|---|---|---|---|
| `Hs256` | `HS256` | `Mac` (>= 32 B) | `jws.verify_hmac` / `jwt.verify_hmac*` (constant-time) | `jws.sign_hmac` / `jwt.sign_hmac` |
| `Hs384` | `HS384` | `Mac` (>= 48 B) | `jws.verify_hmac` / `jwt.verify_hmac*` (constant-time) | `jws.sign_hmac` / `jwt.sign_hmac` |
| `Hs512` | `HS512` | `Mac` (>= 64 B) | `jws.verify_hmac` / `jwt.verify_hmac*` (constant-time) | `jws.sign_hmac` / `jwt.sign_hmac` |
| `EdDsa` | `EdDSA` | `OkpEd25519` | `jws.verify_public` / `jwt.verify_public*` | `jws.sign_with` / `jwt.sign_with` hook |
| `Es256` | `ES256` | `EcP256` | `jws.verify_public` / `jwt.verify_public*` | `jws.sign_with` / `jwt.sign_with` hook |
| `Es384` | `ES384` | `EcP384` | `jws.verify_public` / `jwt.verify_public*` | `jws.sign_with` / `jwt.sign_with` hook |
| `Rs256` | `RS256` | `Rsa` (2048–8192 b) | `jws.verify_public` / `jwt.verify_public*` | `jws.sign_with` / `jwt.sign_with` hook |
| `Ps256` | `PS256` | `Rsa` (2048–8192 b) | `jws.verify_public` / `jwt.verify_public*` | `jws.sign_with` / `jwt.sign_with` hook |

`jws.verify_with`, `jwt.verify_with`, `jws.sign_with`, and `jwt.sign_with`
expose zero-authority callback hooks for plugging external or hardware-backed
asymmetric signers and verifiers into the strict header/claims pipeline.

## Security invariants

1. **No `"alg": "none"`**: `jwk.Allow` is non-empty by construction and `jwk.Alg`
   has no `none` variant.
2. **Type-enforced key family isolation (RFC 8725 §2.1)**: `jwk.PublicKey` and
   `jwk.HmacKey` are distinct opaque types, and every key carries its family
   (`Mac`, `Rsa`, `EcP256`, `EcP384`, `OkpEd25519`) plus an optional pinned
   `alg`. Cross-family or pin mismatches fail with `WrongKey` before verifying.
3. **Strict cryptographic key validation**:
   * Ed25519 rejects all 8 small-order and noncanonical encodings (`ed25519.weak_point`).
   * NIST P-256 and P-384 verify both affine coordinates `< p` and
     `y^2 = x^3 - 3x + b (mod p)` (SEC 1 v2.0 §3.2.2.1).
   * RSA enforces minimal unsigned big-endian moduli of 2048–8192 bits (odd)
     and odd exponents >= 3 up to 4 bytes (RFC 7518 §§3.3, 6.3.1).
   * HMAC enforces RFC 7518 §3.2 minimum key lengths (32 / 48 / 64 bytes) and
     compares tags in constant time via `std.hmac.equal`.
   * Private JWK members (`d`, `p`, `q`, `dp`, `dq`, `qi`, `oth`) reject single
     keys and entire JWK Sets with `PrivateKey`.
4. **Strict framing & verify-before-claims**: tokens are capped at `MAX_TOKEN`
   (64 KiB), require exactly three canonical unpadded base64url segments, reject
   duplicate JSON keys, unknown `"crit"` headers, and `"b64": false` (RFC 7797),
   and never parse or validate claims until the signature verifies.
5. **Deterministic claim checks**: `claims.ValidationOptions` takes explicit
   `now_unix_secs` and applies `leeway_secs` with saturating arithmetic. `aud`
   supports both single string and string array, and unexpected `aud` claims are
   rejected by default per RFC 7519 §4.1.3.

## Modules

* **`jwk`**: `Alg`, `KeyFamily`, `Allow`, `Fault`, `Claim`, `Error`,
  `PublicKey`, `PublicKeys`, `HmacKey`, `HmacKeys`, `ed25519_key`, `p256_key`,
  `p384_key`, `rsa_key`, `hmac_key`, `parse_public_jwk`, `parse_public_jwks`,
  `parse_hmac_jwk`, `parse_hmac_jwks`, `find_public_by_kid`, `filter_public`,
  `find_hmac_by_kid`, `filter_hmac`, `canonical_jwk_json`, `thumbprint_jwk`,
  `thumbprint_public`, `thumbprint_hmac`.
* **`jws`**: `MAX_TOKEN`, `Header`, `Jws`, `parse_header`, `peek_header`,
  `verify_hmac`, `verify_public`, `verify_with`, `sign_hmac`, `sign_with`.
* **`claims`**: `Claims`, `ValidationOptions`, `options`, `options_allow`,
  `with_leeway`, `with_iss`, `with_iss_any`, `with_aud`, `with_aud_any`,
  `with_sub`, `with_required`, `parse`, `validate`.
* **`jwt`**: `Jwt`, `verify_hmac`, `verify_hmac_set`, `verify_public`,
  `verify_public_set`, `verify_with`, `sign_hmac`, `sign_with`.

## Verification

```sh
hirsel fmt --check .
hirsel check .
hirsel test . --all --rerun
hirsel pack . -o /tmp/jwt-test.hirselpkg
hirsel audit . --frozen
```

See [NOTICES.md](NOTICES.md) for RFC references, test-suite attribution, and
licenses.
