# Security

## Supported versions

Only the latest release receives security fixes. Versions 0.3.x and earlier
stream without encryption or authentication and are not supported.

## Reporting a vulnerability

Do not open a public issue. Use
[Report a vulnerability](https://github.com/ik3rurru/WindowDeck/security/advisories/new)
in the repository's Security tab, which creates a private advisory.

Include the version of both ends (`windowdeck-host --version`,
`windowdeck-client --version`), the steps to reproduce it and its impact.
Review the logs before attaching them: they contain IP addresses and computer
names.

WindowDeck is a personal project with no guaranteed response times; the first
reply usually arrives within a few days.

## Scope

Current guarantees and limits: [README](README.md#seguridad-actual) and
[ADR 0022](docs/adr/0022-pairing-and-encryption.md). Out of scope are attacks
that require controlling the PC or the Deck, or running code under the user's
account, as well as the information revealed by mDNS and traffic patterns.
