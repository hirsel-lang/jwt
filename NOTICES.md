# References and Notices

`hirsel.ai/jwt` uses the repository MIT license. Its protocol semantics,
security hardening invariants, and conformance test laws were informed by the
IETF JOSE/JWT specifications, `hirsellang/core/std/jwt.hirsel`, and the
following reference implementations and test suites:

* [RFC 7515 — JSON Web Signature (JWS)](https://www.rfc-editor.org/rfc/rfc7515)
  defines Compact Serialization, protected header rules (`crit`), and Appendix
  A.1 (`HS256`), A.2 (`RS256`), and A.3 (`ES256`) test vectors.
* [RFC 7517 — JSON Web Key (JWK)](https://www.rfc-editor.org/rfc/rfc7517)
  defines JWK and JWK Set parsing, `use` / `key_ops` compatibility, and
  Appendix A.1–A.3 key set fixtures.
* [RFC 7518 — JSON Web Algorithms (JWA)](https://www.rfc-editor.org/rfc/rfc7518)
  defines minimum HMAC key lengths (§3.2), RSA key sizes (§3.3), and ECDSA
  IEEE P1363 signature encoding (§3.4).
* [RFC 7519 — JSON Web Token (JWT)](https://www.rfc-editor.org/rfc/rfc7519)
  defines registered claims (`iss`, `sub`, `aud`, `exp`, `nbf`, `iat`, `jti`),
  single-string vs. string-array `aud` semantics, and §4.1.3 audience rejection.
* [RFC 7638 — JSON Web Key (JWK) Thumbprint](https://www.rfc-editor.org/rfc/rfc7638)
  defines canonical required-member JSON ordering and the §3.1 RSA SHA-256
  thumbprint vector.
* [RFC 7797 — JWS Unencoded Payload Option](https://www.rfc-editor.org/rfc/rfc7797)
  (`b64: false` refusal).
* [RFC 8037 — CFRG Elliptic Curve Diffie-Hellman (ECDH) and Signatures in JOSE](https://www.rfc-editor.org/rfc/rfc8037)
  defines `EdDSA` (`OKP`/`Ed25519`), Appendix A.2/A.4/A.5 test vectors, and
  the Appendix A.3 Ed25519 JWK Thumbprint vector.
* [RFC 8725 — JSON Web Token Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725)
  defines algorithm allow-listing, `"alg": "none"` prohibition, and key-family
  isolation against algorithm-confusion attacks.
* [SEC 1 v2.0 §3.2.2.1](https://www.secg.org/sec1-v2.pdf) and
  [Project Wycheproof](https://github.com/C2SP/wycheproof)
  informed NIST P-256/P-384 on-curve validation (`x = 0`, `x = p`, off-curve
  points) and Ed25519 small-order torsion point rejection.
* [Keats/jsonwebtoken](https://github.com/Keats/jsonwebtoken/tree/086698c51620fb4fe113e3e1c0e7825b52108b25)
  informed `ValidationOptions` ergonomics, multi-issuer/multi-audience
  allow-lists, required claims handling, JWK thumbprint vectors (`src/jwk.rs`,
  `src/validation.rs`, `tests/hmac.rs`).
* [golang-jwt/jwt](https://github.com/golang-jwt/jwt/tree/fbcecfe98dc2c57aade2cf21eea0ff1e757ae201)
  informed claim type validation, `Bearer ` prefix rejection, custom JSON claim
  preservation, and validator edge cases (`validator_test.go`, `parser_test.go`).

## Keats/jsonwebtoken (MIT License)

```text
The MIT License (MIT)

Copyright (c) 2015 Vincent Prouillet

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## golang-jwt/jwt (MIT License)

```text
Copyright (c) 2012 Dave Grijalva
Copyright (c) 2021 golang-jwt maintainers

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## Project Wycheproof (Apache-2.0)

`laws/wycheproof_vectors.hirsel` holds all 401 cases of
`testvectors_v1/json_web_signature_test.json` and all 26 cases of
`testvectors_v1/json_web_key_test.json` from
[C2SP/wycheproof](https://github.com/C2SP/wycheproof/tree/cb2308fa39a7451e03405ef4796d62dc9924d82d)
at `cb2308fa39a7451e03405ef4796d62dc9924d82d`, reformatted, with the private members of
asymmetric keys left out. The license is in `laws/LICENSE-WYCHEPROOF`.

* Signature cases 41 of 401 are refused before a signature check because they need an
  algorithm or key purpose outside this package: RS384, RS512, PS384, PS512, ES512, and
  keys marked for encryption.
* Signature cases 372 and 373 are published as valid but contain a character RFC 7515
  section 2 forbids. They are refused.
* Signature cases 367 and 370 are published as invalid but repeat valid case 357 byte for
  byte. They verify.
* Key case 1 mixes an HMAC and a public key. The public parser refuses the set; the HMAC
  parser uses its half.
* Key case 7 has the ROCA weakness, which this package does not detect.

The encryption vectors do not apply: this package has no JWE.

## JOSE Cookbook

ietf-jose/cookbook 13692b68bfc18b99557a5b1ed311fd5077bfff04, RFC 7520 section 4. Cases 4.1 and 4.4 verify, 4.2 and 4.3 use unsupported PS384 and ES512, and 4.5 needs detached content. Cases 4.6–4.8 require JSON serialization outside this compact API.

This is free and unencumbered software released into the public domain.

Anyone is free to copy, modify, publish, use, compile, sell, or
distribute this software, either in source code form or as a compiled
binary, for any purpose, commercial or non-commercial, and by any
means.

In jurisdictions that recognize copyright laws, the author or authors
of this software dedicate any and all copyright interest in the
software to the public domain. We make this dedication for the benefit
of the public at large and to the detriment of our heirs and
successors. We intend this dedication to be an overt act of
relinquishment in perpetuity of all present and future rights to this
software under copyright law.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.
IN NO EVENT SHALL THE AUTHORS BE LIABLE FOR ANY CLAIM, DAMAGES OR
OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE,
ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR
OTHER DEALINGS IN THE SOFTWARE.

For more information, please refer to <http://unlicense.org>
