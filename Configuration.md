# Configuration

Everything is set through environment variables. Put them in
`/etc/sendwerk/sendwerk.env` with mode 600, or pass them to the container. Keep
secrets out of the unit file and out of version control.

## Core

| Variable | Default | Meaning |
| --- | --- | --- |
| `SENDWERK_ADDR` | `127.0.0.1:8080` | Listen address. Leave it on loopback behind a reverse proxy. |
| `SENDWERK_STORAGE` | `data/chunks` | Chunk directory when no S3 backend is configured. |
| `SENDWERK_DB` | `data/transfers.db` | The redb file with transfers, accounts, sessions and events. |
| `SENDWERK_CHUNK_SIZE` | `5242880` | Chunk size in bytes. It must fit the proxy body limit. |
| `SENDWERK_SWEEP_SECONDS` | `300` | Interval of the housekeeping pass. |
| `SENDWERK_RETENTION_DAYS` | `30` | Days a finished transfer row is kept after expiry; `0` keeps it forever. |
| `SENDWERK_READ_SLOTS` | `8` | Chunks held in memory at once across all downloads. |
| `SENDWERK_SHUTDOWN_GRACE` | `20` | Seconds a stop may take to finish open downloads. |
| `SENDWERK_BASE_URL` | unset | Public address with path prefix, used in mail links. |
| `SENDWERK_TRUST_PROXY` | trusted from loopback/private | Whether `X-Real-IP` and `X-Forwarded-For` are believed. Set `0` when the port faces the internet directly. |

## Access and accounts

| Variable | Meaning |
| --- | --- |
| `SENDWERK_AUTH_REQUIRED` | Sign in is required by default. Set `0` only for a local test; on the internet it lets anyone upload and create an account. |
| `SENDWERK_ACCESS_CODE` | Shared code asked before login and upload. Without a value the first start generates one and writes `access-code.txt` beside the database. |
| `SENDWERK_ADMIN_EMAILS` | Comma separated addresses. An account with one of these addresses sees `/admin`. |

Register the first account with an address from `SENDWERK_ADMIN_EMAILS`; there
is no other way to make an administrator. In `/admin` you can set a quota in MB
for every account, disable accounts and read the event log. An account without a
quota has no limit.

## Mail

Mail features are off until SMTP is configured:

| Variable | Meaning |
| --- | --- |
| `SENDWERK_SMTP_HOST`, `_PORT`, `_USER`, `_PASS` | SMTP server and credentials. |
| `SENDWERK_SMTP_FROM`, `_FROM_NAME` | Sender address and display name. |
| `SENDWERK_BASE_URL` | Public URL used in mail links. Set it when a path prefix or custom domain is used. |

The sending domain needs SPF, DKIM and DMARC. `install.sh --check-mail` reads the
zone and names missing records. Mail can be used for download notices, expiry
reminders, file requests and access codes by mail.

## Storage

Local disk is the default. For S3 compatible storage set:

```bash
SENDWERK_S3_BUCKET=...
SENDWERK_S3_ENDPOINT=https://s3.example.org
SENDWERK_S3_ACCESS_KEY=...
SENDWERK_S3_SECRET_KEY=...
SENDWERK_S3_REGION=us-east-1
SENDWERK_S3_PREFIX=sendwerk/
```

The client uses path-style requests and SigV4. Switching storage does not move
existing chunks: transfers whose bytes lived in the old place answer 404 from
then on. Change the backend on an empty instance or move the chunks
deliberately.

## Virus scanning

Set `SENDWERK_CLAMAV_ADDR=127.0.0.1:3310` (host or sidecar) to scan every
completed upload with clamd before the link exists. A hit closes the transfer.
If clamd is unreachable, the upload is refused instead of being passed silently.
Encrypted transfers cannot be scanned.

## Single sign on with OIDC

Set `SENDWERK_OIDC_ISSUER`, `SENDWERK_OIDC_CLIENT_ID` and, for a confidential
client, `SENDWERK_OIDC_CLIENT_SECRET`. Optional values:

- `SENDWERK_OIDC_SCOPES` (default `openid email profile`)
- `SENDWERK_OIDC_REDIRECT_URI`
- `SENDWERK_OIDC_ALLOWED_DOMAINS` to restrict sign in to listed mail domains
- `SENDWERK_OIDC_ADMIN_DOMAINS` to make staff from those domains admins
- `SENDWERK_OIDC_REQUIRE_VERIFIED=0` to allow unverified addresses

SAML is not implemented; the button explains that and answers 501.

## Branding

`SENDWERK_BRAND_NAME`, `SENDWERK_BRAND_COLOR`, `SENDWERK_BRAND_LOGO` and
`SENDWERK_BRAND_FOOTER` change the name, accent colour, logo and footer without
an upload dialog.

## Requests, abuse and webhooks

- `SENDWERK_REQUEST_MAX_BYTES`: overall ceiling for a file request without its own
  ceiling; default 5 GB.
- `SENDWERK_DRAFT_HOURS`: hours before an unfinished upload gives its chunks
  back; default 48, `0` disables cleanup.
- `SENDWERK_UPLOADS_PER_HOUR` and `SENDWERK_UPLOAD_BYTES_PER_HOUR`: upload limits
  per network block.
- `SENDWERK_ABUSE_EMAIL`: recipient of reports from `/abuse`; falls back to the
  first admin address.
- `SENDWERK_WEBHOOK_URL` and `SENDWERK_WEBHOOK_SECRET`: one signed POST per
  event (`transfer.created`, `transfer.completed`, `transfer.downloaded`) with
  `X-Sendwerk-Signature: sha256=<hmac>`. There is no queue and no retry.

The full commented list is in
[`.env.example`](https://github.com/sebastianhochreiter/sendwerk/blob/main/.env.example).
