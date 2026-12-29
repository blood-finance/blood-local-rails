# Contributing to `blood-local-rails`

`blood-local-rails` is a pure, deterministic, zero-capability (`caps: []`) regional instant-payment rail validation, canonical account/proxy normalization, scheme-limit verification, and ISO 20022 `pacs.008` rail-profile mapping library written in Blood.

## Non-Negotiable Invariants

- **`caps: []` stays empty:** Never add `.Fs`, `.Net`, `.Clock`, `.Env`, or `.Process` to `package.blood` or add host-service `needs` to production functions.
- **Zero floating-point math:** All scheme caps, minor-unit amounts, check-digit algorithms (ATO mod-89, ABA mod-10, ISO 7064 Mod-97-10, Vocalink Mod10/Mod11/DblAl), and length checks use exact integer and ASCII-byte arithmetic.
- **Strict regional rail correctness:** Reject invalid currencies, zero or over-cap amounts, malformed identifiers, non-ASCII or control bytes, invalid check digits, and invalid national prefixes fail-closed.
- **Deterministic canonicalization:** Every normalizer (`normalize_bsb`, `normalize_payid`, `normalize_iban`, `normalize_bic`, `normalize_uk_sort_code`, `normalize_uk_account_number`) must be idempotent and produce canonical wire-ready identifiers.

## Local Verification

```sh
blood check --all-errors
blood lint
blood test
blood test --release --engine native
blood test --release --guard=underflow
blood test --release --asan
blood test --fuzz 5s
blood bench --samples 10 --min-ms 150
blood-mutants --repo . --workers 4 --fail-under 85
```

Keep benchmarks in `bench_tests.blood` so downstream `caps: []` consumers resolve cleanly. Contributions are dual-licensed under **`MIT OR Apache-2.0`**.
