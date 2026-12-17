# Installation

## Requirements

- Linux on x86_64. The published release binary is statically linked against
  musl, so the target needs no C library and no Rust toolchain.
- For `install.sh`: Debian or Ubuntu with systemd, root access, a domain name
  pointing at the server, and ports 80 and 443 reachable for the certificate.
- Disk space for the redb database and the uploaded chunks, or an S3 compatible
  bucket for the chunks.
- To build from source: Rust 1.89 or newer. `ring` needs a C compiler for the
  musl target, for example `musl-tools`.

The published container image is also x86_64. ARM binaries are not part of the
0.8.0 release.

## One-line installer

```bash
curl -fsSL https://raw.githubusercontent.com/sebastianhochreiter/sendwerk/main/install.sh | sudo bash
```

The installer:

1. checks the host and downloads the release binary plus its checksum;
2. verifies the checksum;
3. asks once for the public hostname and a mail address;
4. installs the systemd unit, an environment file and nginx;
5. requests a certificate and starts the service;
6. prints the URL and access code at the end.

Run it a second time to upgrade; data is kept. `--uninstall` removes the
program and keeps the data. `--check` only prints what it would do. To read the
script first:

```bash
curl -fsSL -O https://raw.githubusercontent.com/sebastianhochreiter/sendwerk/main/install.sh
less install.sh && sudo bash install.sh
```

After installing, see [Configuration](Configuration) for the environment file
and [Operations](Operations) for backups.

## Manual install with systemd

The full ten-minute path with proof commands is in
[DEPLOY.md](https://github.com/sebastianhochreiter/sendwerk/blob/main/DEPLOY.md).
The short form:

```bash
# build or copy the static binary
install -m 755 sendwerk /opt/sendwerk/sendwerk

useradd --system --home /var/lib/sendwerk --shell /usr/sbin/nologin sendwerk
install -d -o sendwerk -g sendwerk -m 750 /var/lib/sendwerk
install -d -o sendwerk -g sendwerk -m 750 /var/lib/sendwerk/chunks
install -d -m 700 /etc/sendwerk
install -m 600 .env.example /etc/sendwerk/sendwerk.env
$EDITOR /etc/sendwerk/sendwerk.env

install -m 644 deploy/sendwerk.service /etc/systemd/system/sendwerk.service
systemctl daemon-reload
systemctl enable --now sendwerk
systemctl status sendwerk
curl -s http://127.0.0.1:8093/status
```

The unit in `deploy/sendwerk.service` is hardened and can write only to
`/var/lib/sendwerk`. Keep secrets in `/etc/sendwerk/sendwerk.env` (mode 600),
never in the unit file; `systemctl cat` prints the unit.

## Reverse proxy

Copy the location block from `deploy/nginx-sendwerk.conf` into the server that
holds your certificate. Sendwerk builds links from `X-Forwarded-Prefix`; the
proxy must pass it when the instance is served under a path such as
`/sendwerk`. Also forward the scheme so cookies get the `Secure` flag behind
TLS. Reload or restart nginx after the change and check the headers on the
public URL.

## Docker

```bash
docker run -d --name sendwerk \
  -p 8080:8080 \
  -v sendwerk-data:/data \
  ghcr.io/sebastianhochreiter/sendwerk:v0.8.0
```

The volume is mandatory and holds `transfers.db`, the chunks and the generated
`access-code.txt`. Without it, a restart starts an empty instance. The image
runs as uid 10001, listens on 8080 and sets `SENDWERK_AUTH_REQUIRED=1` by
default. Read the first access code from the container log or
`/data/access-code.txt`. Put a TLS-terminating reverse proxy in front for a
public deployment.

The same image is available for Runtipi through the store at
`https://github.com/sebastianhochreiter/sendwerk-appstore`.

## Build from source

```bash
cargo build --release --target x86_64-unknown-linux-musl
install -m 755 target/x86_64-unknown-linux-musl/release/sendwerk /opt/sendwerk/sendwerk
```

The binary is checked against a 5 MiB size budget in CI. `cargo build` without
the release profile produces a larger dynamic binary for local development.

## Updating

- One-line installer: run it again; it replaces the binary and keeps the data.
- Manual install: keep the old binary, install the new one and restart the
  service. Verify `systemctl is-active` and `/status`.
- Optional automatic updates: install `deploy/sendwerk-update.sh` and the
  provided service and timer. It checks the release checksum, swaps the binary,
  restarts the service and restores the previous binary when `/status` does not
  answer. See [Operations](Operations).

Before any upgrade, make a backup. The database is a redb file with a format
version; do not downgrade or replace it with an incompatible version.
