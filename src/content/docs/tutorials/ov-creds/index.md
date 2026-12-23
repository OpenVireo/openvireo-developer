---
title: "Build ov-creds: what we’re building"
description: "A tutorial series in Rust: a command-line tool that keeps git, Docker and SSH credentials in an encrypted vault instead of plaintext files."
sidebar:
  label: Overview
  order: 0
---

If you use git over HTTPS, there may be a file called `~/.git-credentials` on your machine with a token in it, in
plain text. If you have run `docker login` on a server, there is probably a `~/.docker/config.json` with a
password in base64, which is the same thing with more steps. `~/.ssh` often has a private key or two with no
passphrase.

Any program you run can read those files. They also stay behind on old laptops, end up in backups, and have to be
set up again on every new machine.

In this series we build `ov-creds`, a small command-line tool that moves them into an
[OpenVireo](https://openvireo.com) vault. The vault is encrypted on your device before it syncs, so the same
credentials turn up on your other machines and the server never sees them.

## Where we're going

This is the goal, not something you can run today. By Part 5, a new machine should need this much setup:

```console
$ ov-creds login dev@example.com
$ ov-creds setup git
$ ov-creds setup docker

$ git push
Everything up-to-date
$ docker pull ghcr.io/example/private-app
```

There's no token to paste and no plaintext file. Git and Docker both know how to ask another program for
credentials, and `ov-creds` will be that program.

## The parts

| Part | Title | What you can do at the end |
| --- | --- | --- |
| 0 | What we're building | You're reading it |
| 1 | [Signing in from Rust](/tutorials/ov-creds/part-1-signing-in/) | Sign in from a terminal, and stay signed in |
| 2 | [A git credential helper](/tutorials/ov-creds/part-2-git-credential-helper/) | `git push` with a token from your vault |
| 3 | Finding the right credential | Use several accounts, and have each repo get the right token |
| 4 | Staying unlocked, and locking again | Fast helpers that lock themselves after a while |
| 5 | A Docker credential helper | `docker login` with nothing in `config.json` |
| 6 | Sharing tokens with a team | Rotate a deploy token once, for everyone |
| 7 | An SSH agent backed by the vault | No private keys on disk |
| 8 | Shipping it | Install it with one line |

Parts 1 and 2 are ready. The others will be linked here as they're published, and their details may change on the way.

## How it fits together

`ov-creds` is a thin layer. The hard parts (signing in, encryption, the vault format, merging edits from two
devices) are in [`openvireo-core`](/bindings/rust/), the Rust library that the OpenVireo apps run on.

```text
   git          docker         ssh
    │             │             │        each has its own way of asking
    ▼             ▼             ▼
┌─────────────────────────────────────┐
│ ov-creds                            │  what we write: protocols, matching, prompts
├─────────────────────────────────────┤
│ openvireo-core                      │  sign-in, encryption, vaults, sync
├─────────────────────────────────────┤
│ the Host                            │  what we write: HTTP, keychain, files, clock, logs
└─────────────────────────────────────┘
                  │
                  ▼  ciphertext only
       account server + sync server
```

We write the layer above the core *and* the layer below it, because the core does no I/O of its own. It never opens
a socket or a file, and it never reads the clock. When it needs one of those, it calls a **Host**: a handful of
traits that your program implements.

It looks like extra work, but it's why the same core runs in a browser, on a phone and in a terminal, each of which
has its own idea of an HTTP client and a safe place for secrets. It also makes testing easy. Swap the HTTP part for
an in-memory server, and a full sign-in runs in a unit test with no network.

Writing that Host is most of Part 1.

## What you need

- **Rust 1.98 or later**, from [rustup](https://rustup.rs). You should be comfortable with `async`, traits and
  `Result`. The posts explain every call into the core.
- **macOS or Linux.** On Linux the session goes in the Secret Service, so you need a running keyring such as GNOME
  Keyring or KWallet. Windows comes later in the series.
- **An OpenVireo account.** The free plan is enough. [Create one](https://app.openvireo.com) and save the Emergency
  Kit, because you'll need the Secret Key in it. Consider a separate account for trying things out.

## The code

Everything is at [github.com/openvireo/ov-creds](https://github.com/openvireo/ov-creds), under MIT or Apache-2.0.
Each part has a tag, so `git checkout part-1` gives you the code exactly as Part 1 leaves it. It's written to be
read, so it picks the plain way of doing something over the clever one and leaves features out.

Next: [Part 1, signing in from Rust](/tutorials/ov-creds/part-1-signing-in/).
