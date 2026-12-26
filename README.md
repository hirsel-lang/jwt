# JWT claim policy (`hirsel.ai/jwt@1`)

`std.jwt` verifies and signs tokens, reads JWKs and JWK Sets, and checks one issuer and one
audience. This package adds the claim policies that `std.jwt.Rules` does not express:

* several accepted issuers or audiences;
* a required subject;
* registered claims that must be present;
* `exp`, `nbf`, `iat` or an unexpected `aud` left unchecked on request.

It holds no token, key or signature code of its own. Bind it with
`hirsel add hirsel.ai/jwt@1 --as jwt_pkg`.

```hirsel
fn verify_bearer(
    token: String,
    jwks_json: String,
    now_secs: u64,
) -> Result[std.jwt.Jwt, claims.Error] {
    let keys = std.result.map_err(
        std.jwt.jwks_public(jwks_json),
        fn(take e: std.jwt.Error) -> claims.Error {
            claims.Token(take e)
        },
    )?
    let opts = claims.with_aud(
        claims.with_iss_any(
            claims.options(std.jwt.EdDsa, now_secs),
            ["https://auth.example", "https://auth2.example"],
        ),
        "my-service",
    )
    jwt.verify_public_set(token, opts, keys)
}
```

## Modules

* **`jwt`**: `verify_public`, `verify_public_set`, `verify_hmac`, `verify_hmac_set` and
  `verify_with` (a caller's verifier). Each runs the `std.jwt` verification of the same kind,
  then `claims.validate`. Claims are read only after the signature verifies.
* **`claims`**: `Claim`, `Error`, `ValidationOptions`, `options`, `options_allow`,
  `with_leeway`, `with_iss`, `with_iss_any`, `with_aud`, `with_aud_any`, `with_sub`,
  `with_required` and `validate`.

`claims.Error` is `Token(std.jwt.Error)` when `std.jwt` refuses the token, and otherwise names
the policy that failed: `Missing`, `Mismatch`, `Expired` or `NotYetValid`.

## Policy

`claims.options(alg, now_unix_secs)` accepts one algorithm, requires `exp`, allows no leeway,
checks `exp`, `nbf` and `iat`, and refuses an `aud` the caller did not ask for (RFC 7519
§4.1.3). `now_unix_secs` is always the caller's: nothing here reads a clock. A token is
`Expired` from `exp + leeway_secs`, and leeway saturates at both ends of the clock. An `aud`
that is present but empty is refused whatever the options say.

HMAC keys are `Secret[Bytes]` values held by `std.jwt.HmacKey`. The public-key entry points
reach no `Secret`.

See [NOTICES.md](NOTICES.md) for references and licenses.
