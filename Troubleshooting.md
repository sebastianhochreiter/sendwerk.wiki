# Troubleshooting

Start with the service log and the health endpoint:

```bash
systemctl status sendwerk
journalctl -u sendwerk -n 100
curl -s http://127.0.0.1:8093/status
```

## Common problems

| Symptom | Likely cause | What to do |
| --- | --- | --- |
| Upload answers 413 | Proxy body limit is smaller than `SENDWERK_CHUNK_SIZE`, or nginx `client_max_body_size` is too small. | Raise the proxy limit above the chunk size, or lower `SENDWERK_CHUNK_SIZE`, then restart both. Default chunk size is 5 MB. |
| Request or login redirects to another path | The reverse proxy does not pass `X-Forwarded-Prefix`, or `SENDWERK_BASE_URL` is wrong. | Pass the prefix in nginx and set `SENDWERK_BASE_URL` including the prefix. |
| `/rest/transfer` answers 401 although a session exists | The instance has an access code and the request has no access cookie. | Get the access cookie by opening `/?code=...` or submitting the access form, then send it with the request. |
| Link answers 410 or 404 | Transfer expired, reached its download limit, was closed or deleted. | Check `/my`; 410 means expired or closed, 404 means unknown or already swept. |
| Mail does not arrive | SMTP not set, wrong credentials, missing SPF/DKIM, or wrong public URL in the mail. | Check `SENDWERK_SMTP_*`, run `install.sh --check-mail`, test a simple mail, check the spam folder. |
| Encrypted transfer has no mail, scan, preview, ZIP or QR | These features are unavailable for end-to-end encrypted transfers. | Untick encryption for that transfer if you need one of them and accept that the server sees the files. |
| Upload cannot be resumed | The key is kept only in `sessionStorage` of that tab. | Resume in the same tab and browser; a new tab or browser cannot decrypt the old chunks. |
| Container restarts with empty data | No volume mounted at `/data`. | Mount a persistent volume at `/data`; the database and chunks live there. |
| Browser bookmark to `/?code=...` stopped working | Access codes change or the code was rotated. | Enter the current code through the form; the generated code is in `access-code.txt` beside the database. |
| Virus scan refuses uploads | `SENDWERK_CLAMAV_ADDR` points at an unreachable clamd or a scan found a hit. | Check clamd and the log; a hit closes the transfer on purpose. |
| S3 requests fail with 403 or 500 | Credentials, endpoint, region or bucket policy; some providers need S3 API enabled per zone. | Test with the provider's S3 tool and check endpoint and path-style support. |
| Disk full | Chunks, database growth or logs. | Check `du`, wait for the sweep or shorten retention, clean old logs, expand the volume. |
| Downloads are slow or memory grows | Too many concurrent downloads or too many read slots. | Lower `SENDWERK_READ_SLOTS` or limit concurrency at the proxy; keep downloads streaming. |

## Reverse proxy network errors

After changing nginx, use `nginx -t && systemctl restart nginx`. A reload can
leave old workers serving the old configuration. Sendwerk binds to
`127.0.0.1` by default; the proxy must connect locally or through a private
network.

## Reset and lost access

- The generated access code is stored in `access-code.txt` beside the database
  when `SENDWERK_ACCESS_CODE` is not set.
- If the access code is lost, stop the service, edit it in the environment file
  (or remove `access-code.txt` to generate a new one), then restart. This does
  not delete transfers or accounts.
- If an account password is lost, a user with `/admin` access can disable the
  account or manage quotas; password reset by mail is not built in. OIDC sign in
  can be another route if configured.

Do not delete `transfers.db` while transfers are still needed; it also holds
accounts, sessions and the audit event log.
