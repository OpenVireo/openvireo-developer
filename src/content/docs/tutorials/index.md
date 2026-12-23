---
title: Tutorials
description: Build something you'll keep using, one part at a time, on the OpenVireo core.
sidebar:
  label: All tutorials
  order: 0
---

## Build ov-creds

A command-line tool in Rust that keeps your git, Docker and SSH credentials in an OpenVireo vault instead of
plaintext files in your home directory. Each part ends with something you can install and use.

| Part | What you build |
| --- | --- |
| [Overview](/tutorials/ov-creds/) | Nothing yet: where the series is going, and how the pieces fit |
| [1. Signing in from Rust](/tutorials/ov-creds/part-1-signing-in/) | `ov-creds login`, `status` and `logout`, with the session in the OS keychain |
| [2. A git credential helper](/tutorials/ov-creds/part-2-git-credential-helper/) | `ov-creds setup git`, so that git gets its tokens from your vault and saves new ones there |

More parts are on the way. The code is at [openvireo/ov-creds](https://github.com/openvireo/ov-creds), with a
git tag for each part.

Looking for something shorter? The [guides](/guides/) cover one task each.
