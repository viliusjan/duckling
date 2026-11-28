# Security policy

Duckling handles the 2FA codes for your other accounts, so security reports are welcome and taken seriously.

## Reporting a vulnerability

Please **do not** open a public issue for a security problem. Report it privately through
[GitHub private vulnerability reporting](https://github.com/viliusjan/duckling/security/advisories/new)
(repository → Security → Report a vulnerability).

Please include:
- what is affected and what an attacker could do;
- steps to reproduce, using a throwaway Ente account or the local fake server (`npm run fake-server`), never someone else's account;
- your Duckling version, browser and OS.

Duckling is maintained by one person in their spare time. I will reply as soon as I can, fix confirmed issues before discussing them publicly, and credit you in the release notes unless you prefer otherwise.

## Supported versions

Only the latest version gets security fixes (currently 1.0.0).

## Scope

In scope: the code in this repository and the builds made from it.

Out of scope: Ente's servers and apps (report those to [Ente](https://ente.com)), Firefox itself, and attacks that need malware already running on your device.

## How Duckling handles your data

[PRIVACY.md](PRIVACY.md) explains exactly what is sent, what is stored and where. In short:
- Duckling talks only to your Ente server, over HTTPS. There is no analytics or tracking.
- Your password is never sent or stored, and decrypted codes exist only in memory.
- Permissions: `storage`, `alarms`, `idle`, `clipboardWrite`, `activeTab`. There are no host permissions and no content scripts.
