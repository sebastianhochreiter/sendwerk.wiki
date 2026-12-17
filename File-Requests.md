# File Requests

A file request is the other direction: you ask someone else to upload files to
you. Open `/requests/new`, describe what you need and get a link.

## What you can set

- a title and message the uploader reads first;
- a deadline between 1 and 90 days;
- maximum number of files, minimum and maximum size per file;
- a ceiling over the whole request;
- allowed extensions or blocked extensions;
- whether you want to preview a file in the browser before downloading it;
- how often what arrived may be downloaded;
- an optional password;
- a reminder to the recipient before the deadline;
- a mail to you when files arrive.

## How the uploader sees it

The uploader opens the public request link without an account. The page states
who is asking, what is wanted and until when. Files are checked against the
rules before the first byte is stored, so a wrong type or oversized file is
refused with a clear message instead of being discovered after a large upload.

Everything that arrives becomes a normal transfer in the owner's account, with
the same expiry, download counter and ZIP support. A closed request tells the
visitor that it is closed; an unknown link answers 404.

## Limits that protect the instance

Because the page needs no account, it has its own brakes:

- default ceiling of 5 GB per request (`SENDWERK_REQUEST_MAX_BYTES`) when the
  request sets no ceiling;
- 20 uploads and 2 GB per network block per hour;
- unfinished uploads give their chunks back after `SENDWERK_DRAFT_HOURS`
  (48 hours by default);
- password attempts and uploads are throttled per network block.

The request owner can close a request early from `/requests/{id}`. Closing stops
new uploads; what already arrived stays in the account.

## Tips

- Ask for specific extensions and a per-file ceiling when the request is
  public; a shared link should not be able to fill the disk.
- Use a password for sensitive requests and send the password through a
  different channel.
- Test the link in a private browser window before sending it out.
