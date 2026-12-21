# Eigenpost

Mail of your own, on your own server. Install the whole system with one script, or only the webmail, for the mail
accounts people already have on any IMAP server, Gmail and Outlook included. Free software under the AGPL.

<img src="https://raw.githubusercontent.com/eigenpost/eigenpost/main/docs/images/desktop-light.png" alt="The Eigenpost webmail: the inbox with a conversation open, a second message and a reply tiled beside it" width="100%">

- **Webmail and calendar** on any screen, each domain with its own name, logo and colours
- **Admin app** for domains, mailboxes, who may sign in, DNS records and certificates
- **Mail server** with filters, calendars and contacts, built on mox
- **AI assistants** can read your mail and draft replies; you send

**[eigenpost.github.io](https://eigenpost.github.io)** ·
[Install everything](https://eigenpost.github.io/docs/hosting/server/) ·
[Install only the webmail](https://eigenpost.github.io/docs/hosting/install/) ·
[User's guide](https://eigenpost.github.io/docs/guide/)

## Repositories

| | |
|---|---|
| [eigenpost](https://github.com/eigenpost/eigenpost) | The product: the webmail, the admin app and what they share, in Go and React |
| [installer](https://github.com/eigenpost/installer) | The script that installs and upgrades Eigenpost on a server |
| [mox](https://github.com/eigenpost/mox) | The mail server: our fork of [mox](https://github.com/mjl-/mox), with filters, calendars and contacts added |
| [eigenpost.github.io](https://github.com/eigenpost/eigenpost.github.io) | The website, which also shows the documentation |
| [go-webdav](https://github.com/eigenpost/go-webdav) | Our fork of the library behind the mail server's calendars and contacts |
| [go-smtp](https://github.com/eigenpost/go-smtp) | Our fork of the library that sends mail, with scheduled sending added |

Something broken, or an idea? [Open an issue](https://github.com/eigenpost/eigenpost/issues). Security problems go
[privately](https://github.com/eigenpost/eigenpost/security).
