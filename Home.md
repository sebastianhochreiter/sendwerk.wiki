# Sendwerk Wiki

Sendwerk is a self-hosted file transfer service written in Rust. It sends and
collects files through a web page, keeps data on your own server or in your own
S3 bucket, and encrypts files and file names in the browser by default.

It is one static binary with no PHP, no database server, no CDN and no tracker.
The interface is available in German and English. Sendwerk is pre-1.0 and has
not had an independent security audit.

## Where to start

| I want to... | Read |
| --- | --- |
| Install it on a server | [Installation](Installation) |
| Try it in a few minutes | [Quick Start](Quick-Start) |
| Understand the settings | [Configuration](Configuration) |
| Learn how encryption and access control work | [Security and Encryption](Security-and-Encryption) |
| Send or receive files | [Using Sendwerk](Using-Sendwerk) |
| Ask someone else for files | [File Requests](File-Requests) |
| Run, back up and update an instance | [Operations](Operations) |
| Fix an error | [Troubleshooting](Troubleshooting) |
| Find a short answer | [FAQ](FAQ) |
| Build or contribute | [Development](Development) |

## What Sendwerk is good at

- Sending large files through a link that works in any browser.
- Receiving files from people without an account through a file request.
- Running on a small VPS or on-premises server with one binary and a data
  directory.
- Giving the operator a clear answer to "where are the files and who could open
  them?".

## What it is not

Sendwerk is not a collaboration suite. It has no folders for organising a
library, no calendars, no document editing and no search over content. It is
also not multi-tenant software: run one instance per organisation or team. See
[FAQ](FAQ) and [Security and Encryption](Security-and-Encryption) for limits.

## Help and reports

- Bugs and usage questions: [open an issue](https://github.com/sebastianhochreiter/sendwerk/issues)
  without attaching real customer data.
- Security reports: private vulnerability reporting on the repository or
  `info@sendwerk.eu`. Do not open a public issue for a vulnerability.
- Licence: AGPL-3.0-or-later, with a commercial licence available.
