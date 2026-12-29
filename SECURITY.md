# Security Policy (`blood-local-rails`)

> **Pre-Alpha / Unaudited:** `blood-local-rails` is experimental and has not undergone an independent security or payment-scheme conformance audit. Syntax, checksum, and scheme-profile validators do **not** perform live PayID directory resolution, Confirmation of Payee (CoP), sanctions screening, bank directory allocation lookups, or fraud controls.

## Security Scope

High-priority issues for `blood-local-rails` include:
- Any checksum bypass in ATO ABN mod-89, US ABA mod-10 + Federal Reserve district checks, ISO 7064 Mod-97-10 IBAN validation, or UK Vocalink Mod10 / Mod11 / DblAl modulus checking
- Any scheme-limit or currency-enforcement bypass allowing zero, over-cap, or mismatched-currency payment instructions through `validate_payment_instruction`
- Acceptance of control characters, non-ASCII bytes, invalid lengths, or separator smuggling in canonicalized identifiers or ISO 20022 `pacs.008` profile fields
- Integer overflow, underflow, or panic/trap on untrusted input strings
- Any accidental capability creep out of `caps: []` or introduction of floating-point arithmetic

## Private Disclosure

Do **not** file public issues for security bugs. Report privately via **GitHub Security Advisories** ("Security" → "Report a vulnerability") with a minimal reproducer or seeded test case.
