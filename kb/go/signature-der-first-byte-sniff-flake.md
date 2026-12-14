---
tech: go
tags: [testing, flaky-test, ecdsa, der, asn1, p1363, crypto]
severity: high
---
# Sniffing a signature's first byte for DER fails about one run in 256

## PROBLEM
A test that asserts an ECDSA signature is raw P1363 (`r||s`), not DER, often checks for DER's SEQUENCE tag: `signature[0] == 0x30`. But a raw P-256 signature is 64 random-looking bytes, so its first byte is `0x30` about 1 time in 256. The test then fails at random in CI with "looks like DER", reruns green, and reads as infrastructure noise rather than a wrong assertion.

Seen live: one CI job went red on an unrelated change; `go test -run <Test> -count=3000` reproduced 6 failures in 3,000 runs.

## WRONG
```go
if len(signature) != 64 {
	t.Fatalf("expected 64-byte raw signature, got %d", len(signature))
}
if signature[0] == 0x30 && len(signature) > 8 {
	t.Fatalf("signature looks like DER")
}
```

## RIGHT
```go
// Parse it: a raw r||s starts with 0x30 one time in 256.
var der struct{ R, S *big.Int }
if rest, err := asn1.Unmarshal(signature, &der); err == nil && len(rest) == 0 {
	t.Fatalf("signature parses as DER")
}
```

## NOTES
- General rule: a format check over random bytes must parse the format, not sniff a magic byte.
- Prove a suspected flake with a high `-count` run before and after the fix (here: 6/3000 before, 0/5000 after).
- Check that the new assertion still catches the real thing: an `ecdsa.SignASN1` output must parse, and a raw signature with byte 0 forced to `0x30` must not.
