# Security Policy

otpkit handles authentication secrets, so security reports are taken seriously.

## Reporting a vulnerability

Please **do not open a public issue**. Report privately via
[GitHub Security Advisories](https://github.com/tsctupper/otpkit/security/advisories/new).
You can expect an acknowledgement within a few days and a fix or mitigation plan soon after.

## Supported versions

Only the latest `1.x` release receives security fixes.

## Design notes relevant to reviewers

- Code comparison uses `crypto.timingSafeEqual` and evaluates every window step (no early exit).
- Node fills the returned secret bytes directly with `crypto.randomFillSync`. HMAC takes the caller’s byte view. The library avoids additional JavaScript copies of the seed in generation and verification.
- `verifyTotp` bounds its work (`window` ≤ `MAX_WINDOW`) so untrusted input can't cause unbounded HMAC computation.
- Replay protection and brute-force rate limiting are deliberately left to the application; `matchTotp` returns the matched time step to make the former straightforward.
- There are no runtime dependencies, so no transitive supply-chain surface.

## Enrollment and post-quantum transport

HOTP and TOTP use a symmetric shared secret. Their interoperability depends on the HMAC settings
chosen at enrollment. The application displaying the enrollment URI controls how the seed reaches the
authenticator. Render its QR code locally, keep the URI and manual key out of logs, and protect stored
seeds and backups with managed encryption. A captured seed can generate future codes.

For web enrollment, the deploying application and its TLS provider control key exchange.
Verify post-quantum hybrid negotiation on each hop carrying the seed, including any proxy-to-origin
connection. The npm package itself opens no network connection and stores no credentials.
