# Using Sendwerk

## Sending files

1. Sign in and open the upload page.
2. Choose files or a folder. Folders keep their structure on the page and in
   the ZIP archive.
3. Pick how long the link should live, the download limit and, optionally, a
   password and a short description for the recipient.
4. Leave "Encrypt in the browser" ticked unless you need mail, virus scanning,
   preview, ZIP or a QR code for this transfer.
5. Send the upload. Chunks are uploaded one after another; an interrupted
   upload can be resumed with the same key in the same browser tab.
6. Copy the link and give it to the recipient over a trusted channel.

The browser and the server support the interface in German and English.

## The recipient page

The recipient needs only a browser. The page shows the description, file list
and, for images, a gallery with a lightbox. Clicking an image opens the preview
without leaving the gallery; selecting files and downloading the selection
creates a ZIP with only those files. A preview does not count as a download.

Downloads can be limited and the link can expire. Expired, closed or exhausted
transfers are enforced when a byte is requested, not only when the page is
opened. The sender can get one notice on the first download and a reminder one
day before expiry, if mail is configured.

## Manage transfers

`/my` lists your transfers. From there you can copy a link, resend a mail,
delete a transfer, see the download state and request a new access code where
the transfer uses one.

Administrators see `/admin` with accounts, quotas in MB, disabling an account
and the event log. An account without a quota has no limit.

## Access code by mail

Instead of sharing a link, a sender can bind a transfer to one email address.
Only that address receives an 8-digit code. The code is valid for 15 minutes,
can be used once and is locked after five wrong attempts. The recipient opens
`/code`, enters the address and code, and gets access to that one transfer.

The mail is neutral: it carries the code and the optional reference, not the
file names, description or a link. A new code can be requested after a short
wait; the old code becomes invalid.

## Files, sizes and retention

A normal upload is bounded by the account quota set by an administrator, the
available disk or bucket space, the reverse proxy body limit and
`SENDWERK_CHUNK_SIZE`. A file request has its own ceiling, 5 GB by default when
none is set. Expired chunks are removed by the background sweep; the transfer
row is kept for `SENDWERK_RETENTION_DAYS` (30 by default) and then removed.
