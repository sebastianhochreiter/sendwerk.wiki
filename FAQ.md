# FAQ

## Is Sendwerk free?

Sendwerk is licensed under AGPL-3.0-or-later. There are no licence fees for
running it on your own server. A commercial licence is available for cases
where AGPL is not suitable. If you offer a modified version as a network
service, section 13 of the AGPL requires you to offer its source to users.

## Can I use it for patient data or government files?

Sendwerk is a file transfer tool, not a certified health record or e-government
system. It has no eIDAS qualified signature, no ELGA interface and no
independent security audit. Before using it for health data, check the legal
basis, data processing agreement and technical and organisational measures for
your deployment. Browser encryption protects file contents and names, but the
server still sees sizes, timestamps and file counts, and an unencrypted
transfer is readable by the operator.

## Does the server see my files?

With "Encrypt in the browser" ticked, no: the server stores ciphertext and never
receives the key. Without ticked encryption, the server sees the files and needs
them for virus scanning, preview, ZIP and mail.

## Does encryption work with all features?

No. End-to-end encrypted transfers cannot use Sendwerk mail, access code by
mail, virus scanning, preview, QR codes or ZIP. Untick encryption for a transfer
that needs one of those features.

## Is the encryption quantum-resistant?

AES-256-GCM is currently considered quantum-resistant. Grover's algorithm halves
the effective key to 128 bits, which remains out of reach. This is a statement
about the cipher, not a guarantee that the whole deployment is unbreakable.

## Can someone upload files without an account?

Yes, if you send them a file request from `/requests/new`. The public request
page has its own limits, optional password, deadline and upload rules. Normal
upload pages require sign in or an access code.

## Is there an API?

Yes. The instance serves an OpenAPI description at `/openapi.json`, and uploads
can be made through the REST endpoints under `/rest/` using the same access
cookie or session as the browser. The browser page uses the same API.

## Is deduplication supported?

No. Deduplication is not planned for encrypted transfers: matching plaintext
hashes would weaken the encryption promise and create an oracle. Encrypted
chunks use fresh IVs and keys, so the server cannot compare them.

## Is multi-tenancy supported?

Not inside one instance. Run one Sendwerk instance per organisation or team.
Each instance has its own database, storage and access code, which is simpler
and gives a clean security boundary.

## Are there mobile apps?

No. The web interface works in mobile browsers; there is no native app.

## Why does a download link stop working?

Links have an expiry and optionally a download limit. A transfer can also be
closed by the sender or deleted. Expired transfers answer 410 while the row is
kept; after retention they answer 404.

## How do I get the access code?

If `SENDWERK_ACCESS_CODE` was set in the environment, use that value. Otherwise
the first start generated one and wrote it to `access-code.txt` beside the
database; the installer prints it and the container logs it once.

## How do I report a security issue?

Use GitHub private vulnerability reporting or write to `info@sendwerk.eu` with
the subject `Sendwerk security`. Do not open a public issue with exploit details
or personal data.

## Why is there no version 1.0 yet?

Sendwerk is used in real deployments, but it has not had an independent security
audit and still has known missing features (SAML, multi-tenancy, deduplication,
native packages). The honest description is pre-1.0.
