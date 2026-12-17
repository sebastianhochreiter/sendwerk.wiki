# Operations

## Service and health

The systemd unit is `deploy/sendwerk.service`; the binary usually lives at
`/opt/sendwerk/sendwerk`, data at `/var/lib/sendwerk`, and secrets in
`/etc/sendwerk/sendwerk.env` (mode 600).

```bash
systemctl status sendwerk
journalctl -u sendwerk -n 100
curl -s http://127.0.0.1:8093/status
```

`/status` returns JSON with `"status":"ok"` and the running version. Check the
public URL through the reverse proxy, not only the loopback port.

## Reverse proxy and TLS

Serve Sendwerk behind a TLS-terminating reverse proxy. Forward `X-Forwarded-Prefix`
when the instance is mounted under a path such as `/sendwerk`, and forward the
scheme so cookies receive `Secure`. Check that `Strict-Transport-Security`,
`X-Frame-Options`, `Content-Security-Policy` and `X-Content-Type-Options` are
present on the public response. Set `SENDWERK_BASE_URL` to the public URL
including the prefix so mail links are correct.

When the port faces the internet without a proxy, set
`SENDWERK_TRUST_PROXY=0`; otherwise clients can influence the forwarded address
used for throttling.

## Backup and restore

Two things hold state:

1. `transfers.db` (the redb file);
2. the chunk directory (`SENDWERK_STORAGE`).

When chunks are stored in S3, back up the database and protect the bucket with
your normal cloud backup policy.

```bash
tar czf /var/backups/sendwerk-$(date +%F).tar.gz /var/lib/sendwerk
```

A backup is only proven when restored. Stop the service, restore the directory,
start the service and download a transfer that existed before the backup.

## Automatic updates

`deploy/sendwerk-update.sh` pulls the newest GitHub release, verifies the
published `.sha256`, swaps the binary, restarts the service and puts the previous
binary back as `sendwerk.prev` when `/status` does not answer within ten
seconds.

Install it once:

```bash
sudo install -m 755 deploy/sendwerk-update.sh /usr/local/sbin/sendwerk-update.sh
sudo install -m 644 deploy/sendwerk-update.service /etc/systemd/system/
sudo install -m 644 deploy/sendwerk-update.timer /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now sendwerk-update.timer
sudo systemctl start sendwerk-update.service
journalctl -u sendwerk-update.service -n 20
```

The timer runs daily around 05:30 with jitter and five minutes after boot. For a
second instance, override `SENDWERK_BIN`, `SENDWERK_SERVICE` and
`SENDWERK_HEALTH_URL` in the unit environment.

## Housekeeping

The background sweep removes expired transfers, expired sessions and abandoned
uploads. Relevant settings:

- `SENDWERK_SWEEP_SECONDS` (default 300);
- `SENDWERK_DRAFT_HOURS` (default 48);
- `SENDWERK_RETENTION_DAYS` (default 30; `0` keeps rows forever).

Watch disk usage for the database, chunks and logs. For S3, watch bucket usage
and API errors separately.

## Mail deliverability

Set `SENDWERK_BASE_URL`, SMTP credentials and a sending domain with SPF, DKIM
and DMARC. `install.sh --check-mail` inspects the domain and reports gaps. Test
one mail per provider that matters to you (for example Gmail, Outlook and a
university mailbox). If mail is not configured, features that send mail are
simply off; uploads and downloads still work.

## Going live checklist

- `SENDWERK_AUTH_REQUIRED=1` or a long `SENDWERK_ACCESS_CODE`;
- `SENDWERK_ADMIN_EMAILS` set, first admin registered and quotas assigned;
- all secrets in the environment file, mode 600, none in the unit;
- TLS certificate valid and `Secure` cookies present;
- security headers present;
- SPF, DKIM, DMARC checked and test mails delivered;
- sign in throttle verified;
- a 1 GB transfer uploaded, downloaded and ZIP opened once;
- backup restored once;
- `/status` monitored and disk space checked.
