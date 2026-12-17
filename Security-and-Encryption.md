# Security and Encryption

## The short model

Files are reachable by link, not by account. The full link is the secret. The
server is the place where ciphertext or, for unencrypted transfers, plaintext
lives; protect the server and the link accordingly.

Uploads are gated by `SENDWERK_AUTH_REQUIRED` (on by default) or by
`SENDWERK_ACCESS_CODE`. Registration is gated by the same access code. Accounts
use Argon2id password hashing. Session tokens are 32 random bytes in an
`HttpOnly`, `SameSite=Lax` cookie, with `Secure` behind TLS, and only the SHA-256
hash of a token is stored.

## Encryption in the browser

End-to-end encryption is on by default in the browser since 0.8.0:

- Every 4 MB chunk and every file name is encrypted with AES-256-GCM under a
  random 256-bit key.
- A fresh 96-bit IV is used per chunk. The authenticated data binds the transfer
  id, file id, chunk position and total chunk count, so the server cannot
  reorder, truncate or swap chunks unnoticed.
- The key lives only in the part of the link after `#`. Browsers do not send
  that fragment to the server, so the server stores ciphertext.
- AES-256-GCM is currently considered quantum-resistant: Grover's algorithm
  halves the effective key to 128 bits, which remains out of reach.

What the server still sees: file sizes, timestamps, file count, transfer id and
download counts.

What an encrypted transfer cannot do:

- be sent by Sendwerk mail or use the mailed access code;
- be virus scanned;
- be previewed, zipped or given a QR code;
- be recovered if the link is lost.

The upload page has an "Encrypt in the browser" checkbox. Untick it only when
you need one of the features above and accept that the server then sees the
files. Over the REST API the flag is `encrypted: true`; it stays false by
default there so existing integrations keep working.

Encryption in the browser is not encryption at rest for ordinary transfers and
does not protect against an operator who reads the disk when encryption is off.

## Link protection

- **Password:** a password in front of a link is hashed with Argon2. The cookie
  opens only that one transfer, and the password protects the page, downloads
  and ZIP archive.
- **Access code by mail:** bind a transfer to one address with `code_email` and
  an optional neutral `reference`. The recipient gets an 8-digit code valid for
  15 minutes, single use, five attempts. After five wrong attempts the transfer
  locks until a new code is requested. The mail contains only the code and the
  reference, no link, file name or description. Downloads and failed attempts go
  to the event log.
- **File requests:** public request pages have password protection, per-network
  limits, size and type rules, a deadline and a download limit.

## Server rules

- A transfer accepts chunks only while it is uploading. Once it is available,
  closed or expired, its bytes are final.
- Download limits and download counting happen in one database transaction.
- A preview obeys expiry and the download limit like a download; SVG is never
  shown inline.
- Responses carry `X-Frame-Options: DENY`, `X-Content-Type-Options`,
  `Referrer-Policy: no-referrer` and a Content-Security-Policy.
- Sign in, access code attempts, link passwords and newsletter requests are
  throttled per network block (`/24` for IPv4, `/64` for IPv6), not per single
  address.
- With `SENDWERK_TRUST_PROXY=0`, limits use the connection address instead of
  forwarding headers.

## What Sendwerk does not provide

- No independent security audit and no claim of certification or compliance
  (for example for health records). Evaluate the legal basis and data processing
  agreement for your use case.
- No SAML, no eIDAS qualified signature, and no integration with ELGA or other
  health record systems.
- Multi-tenancy and deduplication are not implemented. Use separate instances
  for separate organisations.
- No protection against an operator who controls the server while a transfer is
  unencrypted.

## Reporting a vulnerability

Do not open a public issue. Use GitHub private vulnerability reporting on the
repository or write to `info@sendwerk.eu` with the subject `Sendwerk security`.
Include what you did, what happened, what you expected and, if possible, a proof
of concept. Receipt is confirmed within three working days. A critical issue
gets a fix within seven days; other accepted issues get a fix or an explanation
within 60 days.
