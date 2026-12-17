# Quick Start

## Try it locally in two minutes

Build the binary, start it on a loopback port and open it in a browser:

```bash
cargo build --release --target x86_64-unknown-linux-musl

SENDWERK_ADDR=127.0.0.1:8080 \
SENDWERK_STORAGE=./data/chunks \
  ./target/x86_64-unknown-linux-musl/release/sendwerk
```

Open <http://127.0.0.1:8080/>, choose a file and copy the link. Check the
process with:

```bash
curl -s http://127.0.0.1:8080/status
```

In this local setup the instance is still protected by default: sign in is
required unless `SENDWERK_AUTH_REQUIRED=0`, and an access code is generated on
first start and written to `access-code.txt` beside the database. Read the log
or that file to get it.

## Install on a server

On a fresh Debian or Ubuntu server with systemd:

```bash
curl -fsSL https://raw.githubusercontent.com/sebastianhochreiter/sendwerk/main/install.sh | sudo bash
```

The installer checks the machine, downloads the signed release, verifies its
checksum, asks for a hostname and a mail address, sets up the service, nginx and
TLS, and prints the address and access code. Running it again upgrades the
binary and keeps the data. See [Installation](Installation) for the manual path
and Docker.

## Make the first account an administrator

There is no setup wizard. Before the first start, put your address in
`SENDWERK_ADMIN_EMAILS`. Open the page, enter the access code, then register with
that address. That account sees `/admin` and can set a quota for every other
account. An account without a quota has no limit.

## First checks

- `curl -s https://your-host/status` returns `"status":"ok"`.
- Without credentials, `POST /rest/transfer` answers 401 and `/my` redirects to
  the login page.
- HSTS, `X-Frame-Options`, CSP and `X-Content-Type-Options` arrive at the client.
- Send yourself a small file, open the link in a fresh browser and download it.
- Make a backup of the data directory and try restoring it once.

## Next steps

- Harden the instance with [Configuration](Configuration).
- Read [Security and Encryption](Security-and-Encryption) before sending
  sensitive data.
- Add monitoring and backups from [Operations](Operations).
