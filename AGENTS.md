# `blood-local-rails` — Agent & Contributor Guide

Regional instant-payment validators & canonical builders: AU NPP/Osko, US FedNow/RTP, EPC SEPA Inst, UK FPS (`caps: []`). (Verified on Blood `0.0.28`.)

## 1. Fast Orientation
```sh
blood map .                  # Package modules & public symbols
blood show blood_local_rails.Error  # Inspect typed error / core definitions
```

## 2. File Map
- `rail.blood` — Shared instruction types, currency/amount bounds, and typed errors
- `au_npp.blood` — AU NPP/Osko BSB, PayID, and ABN checksum validators
- `us_instant.blood` — US FedNow (`FDN`) & RTP ABA routing checksum validators
- `eu_sepa.blood` — 41-country EPC SEPA Instant IBAN/BIC validators
- `uk_fps.blood` — UK Faster Payments sort-code and account-number validators
- `local_rails_tests.blood / bench_tests.blood` — Checksum, rail-limit, fuzz, and benchmark suites

## 3. Hard Invariants
- Strict `caps: []` and zero floats.
- Enforce exact domestic routing checksums, rail value caps, and character-set limits fail-closed.
- Keep `bench_*` functions strictly in `bench_tests.blood` and `blood lint` at `0` findings.

## 4. Mandatory Verification Gate
```sh
blood check --all-errors && blood lint
blood test && blood test --release --engine native
blood test --release --guard=underflow && blood test --release --asan
blood test --fuzz 5s
blood-mutants --repo . --diff origin/main --fail-under 90
```
