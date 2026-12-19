---
title: "Part 1: Signing in from Rust"
description: "Write a Host for the OpenVireo Rust core (HTTP, the OS keychain, a file cache), then use it to sign in from a command-line tool and stay signed in."
sidebar:
  label: 1. Signing in from Rust
  order: 1
---

Code for this part: [`git checkout part-1`](https://github.com/openvireo/ov-creds/tree/part-1)

By the end of this part, this works:

```console
$ ov-creds login dev@example.com
Secret Key (K1-...):
Password:
Signed in as dev@example.com.

$ ov-creds status
Signed in as dev@example.com
  server   https://accounts.openvireo.com
  session  active
  device   trusted
```

Those are two separate processes. The second one knows who you are because the first left a session in the OS
keychain. Sign out and back in, and it asks only for your password, because the device now keeps your Secret Key too.

We'll write the Host first, since the core can't do anything without one, and then the three commands on top.

## Set up the project

`openvireo-core` isn't on crates.io yet, so we depend on a release tag:

```toml title="Cargo.toml"
openvireo-core = { git = "https://github.com/openvireo/openvireo-core", tag = "v1.2.2" }
```

The package is called `openvireo-core` and its library is `ov_core`, so the code says `use ov_core::...`.

The other lines in `Cargo.toml` worth a look are these:

```toml title="Cargo.toml"
[profile.dev.package.argon2]
opt-level = 3
[profile.dev.package.blake2]
opt-level = 3
```

Signing in derives a key from your password with Argon2id over 64 MiB of memory. It's meant to be expensive, and
without optimisation it takes seconds. These lines optimise just that code in debug builds.

## The Host

A `Host` has five parts:

```rust title="src/host.rs"
pub fn make_host() -> Result<Host, OvError> {
    Ok(Host {
        http: Arc::new(Http::new()?),
        store: Arc::new(Keychain),
        cache: Arc::new(FileCache::in_data_dir()?),
        clock: Arc::new(SystemClock),
        log: Arc::new(StderrLog),
    })
}
```

The clock returns the time, and the log prints to stderr. It has to be stderr because in later parts git and Docker
will be reading our stdout. The other three parts need more thought.

### HTTP

The core hands us a finished request and wants a finished response. There are two rules: **don't follow redirects**
and **don't keep cookies**. The requests carry access tokens, and a redirect could send one to a server that the core
never agreed to talk to.

```rust title="src/host.rs"
        let client = reqwest::Client::builder()
            .user_agent(concat!("ov-creds/", env!("CARGO_PKG_VERSION")))
            .redirect(reqwest::redirect::Policy::none())
            .connect_timeout(Duration::from_secs(10))
            .build()
```

reqwest has no cookie jar unless you ask for one, so the second rule takes care of itself. Most of the rest is
copying fields from one struct to another. The part that matters is how failures are reported:

```rust title="src/host.rs"
fn transport_error(e: reqwest::Error) -> TransportError {
    if e.is_timeout() {
        TransportError::Timeout
    } else if e.is_connect() {
        TransportError::Offline // the core falls back to the offline cache
    } else {
        TransportError::Other(e.without_url().to_string())
    }
}
```

A 401 or a 500 isn't a transport error. It's a response, and the core wants to see it. These errors are for when there
was no response at all, and they let the core carry on from its offline copy.

### Secrets: the OS keychain

The `SecureStore` trait is `get`, `set` and `delete`. During a sign-in, the core uses it for two things you wouldn't
want lying around in a file:

- the **refresh token**, which is your session, and
- your **Secret Key**, a random 128-bit key that is combined with your password to decrypt your account. The server
  never has it.

The [`keyring`](https://crates.io/crates/keyring) crate gives us the macOS Keychain, the Linux Secret Service and the
Windows Credential Manager behind one type. Keychain calls can block, sometimes for as long as it takes you to answer
a dialog, so they go on a thread where that's allowed:

```rust title="src/store.rs"
async fn with_entry<T: Send + 'static>(
    key: &str,
    f: impl FnOnce(Entry) -> keyring::Result<T> + Send + 'static,
) -> Result<T, OvError> {
    let key = key.to_owned();
    tokio::task::spawn_blocking(move || f(Entry::new(SERVICE, &key)?))
        .await
        .map_err(|e| OvError::internal(format!("the keychain call failed: {e}")))?
        .map_err(|e| OvError::internal(format!("can't use the OS keychain: {e}")))
}
```

Then each method is a few lines. `get` has the one that's easy to get wrong:

```rust title="src/store.rs"
        with_entry(key, |entry| match entry.get_secret() {
            Ok(secret) => Ok(Some(Zeroizing::new(secret))),
            Err(Error::NoEntry) => Ok(None), // "not there" is an answer; a locked keychain is an error
            Err(e) => Err(e),
        })
        .await
```

If a locked keychain came back as `None`, the core would decide you're signed out, when the truth is that nobody
knows. "It isn't there" and "I couldn't look" have to stay different answers.

`Zeroizing` overwrites the bytes when they're dropped, so a secret doesn't sit in freed memory longer than it has to.

:::note[Why not a file?]
The [`ov` CLI](/cli/) keeps its session in a file that only you can read, which also works on servers and in
containers with no keychain. `ov-creds` runs on your own machine and stays signed in for months, so the keychain is
the better home.
:::

### The offline cache

The cache holds a copy of each vault, so that later parts can answer git without waiting for the network. Everything
the core puts here is already encrypted or is public, so ordinary files are fine. Three choices are worth explaining:

**It's in the data directory, not the cache directory.** The name is misleading. Besides downloaded copies, it can
hold edits that haven't uploaded yet, and the system may empty a real cache directory whenever it likes. Losing those
would lose your work.

**File names are hex.** The core names records by things like user ids and server URLs. Encoding them means a `/` or a
`:` can't surprise us, and neither can a file system that ignores case.

```rust title="src/cache.rs"
    fn path(&self, user_id: &str, name: &str, kind: &str) -> PathBuf {
        self.user_dir(user_id).join(format!("{}.{kind}", hex::encode(name)))
    }
```

**Writes go to a temporary file, which is then renamed.** If the machine crashes halfway through, you still have the
old file or the new one, and never half of each.

```rust title="src/cache.rs"
            fs::create_dir_all(dir)?;
            let mut tmp = new_file_in(dir)?;
            tmp.1.write_all(bytes)?;
            tmp.1.sync_all()?;
            fs::rename(&tmp.0, path)
```

That's the whole Host. The rest of `cache.rs` is reading and listing files.

## A client

With a Host in hand, we can make an `OvClient`:

```rust title="src/session.rs"
        let config = ClientConfig {
            device: DeviceInfo { id: None, name: "ov-creds".into(), platform: Platform::Cli },
            offline: true, // keep the offline cache
            server: None,
        };
        Session { client: OvClient::new(config, host.clone()), host }
```

`device.name` is how this sign-in shows up in your account's list of devices, where you can revoke it if you lose the
laptop. `offline: true` tells the core to use the cache we just wrote.

Everything starts with `client.connect(issuer, …)`. It fetches the account server's public settings, loads any session
that the store has, and returns an `Account`.

## Signing in

First we find out what to ask. On a device that already keeps the Secret Key there's no reason to ask for it again:

```rust title="src/session.rs"
        let secret_key = match account.has_secret_key(email.clone()).await? {
            true => None, // this device is trusted: the core finds the key in the store
            false => Some(prompt.secret("Secret Key (K1-...)")?.trim().as_bytes().to_vec()),
        };
        let password = prompt.secret("Password")?.as_bytes().to_vec();

        let input = LoginInput { email, password, secret_key, totp: None, trust_device: true };
        let mut step = account.login(input, CancelToken::new()).await?;
```

A lot happens inside `login`. The core proves to the server that it knows your password without sending it, using a
protocol called [OPAQUE](https://www.rfc-editor.org/rfc/rfc9807). It then derives the key that unlocks your account
from the password and the Secret Key, and saves the session and (because of `trust_device`) the Secret Key through
the store we wrote.

`login` returns a step and not just a result, because it may not be finished. If the account has two-step sign-in, the
core needs a code:

```rust title="src/session.rs"
                LoginStep::NeedsTotp(challenge) => {
                    let code = prompt.ask("Two-step code")?;
                    step = match account.submit_totp(challenge.clone(), code, CancelToken::new()).await {
                        Err(e) if e.code == OvErrorCode::InvalidMfa => {
                            prompt.say("That code isn't right. Try again.");
                            LoginStep::NeedsTotp(challenge)
                        }
                        result => result?,
                    };
                }
```

A mistyped code is an ordinary event, so we go round again with the same challenge instead of making you retype your
password. After too many wrong codes, the server drops the challenge, the error changes to `mfa_expired`, and the `?`
ends the command.

`CancelToken` lets another task stop a call in progress. We have nothing to cancel from, so each call gets a fresh one.

## Finding the session again

The last thing `login` does is note which server it signed in to. The next run starts from that note:

```rust title="src/session.rs"
    pub async fn account(&self) -> Result<Option<Account>, OvError> {
        let Some(issuer) = self.host.store.get(ISSUER_KEY).await? else { return Ok(None) };
        let issuer = String::from_utf8_lossy(&issuer).into_owned();
        let account = self.client.connect(issuer, CancelToken::new()).await?;
        Ok(account.is_signed_in().then_some(account))
    }
```

The account that comes back is **signed in but locked**, and the difference matters for the rest of the series:

- *Signed in* means we hold a session. We can talk to the server as you.
- *Unlocked* means we hold your keys, in memory. Only then can we read a vault.

The keys disappeared when the `login` process exited. That's a good default, and also a problem: git starts a new
process every time it wants a credential, and nobody wants to type a password on every `git fetch`. Part 4 deals with
that.

`status` uses this and then asks the server whether the session still stands, because you may have revoked it from
another device:

```rust title="src/session.rs"
        account.verify_session(CancelToken::new()).await.map_err(|e| match e.code {
            OvErrorCode::SignedOut => {
                OvError::new(e.code, "the server ended this session; run `ov-creds login` to sign in again")
            }
            _ => e,
        })?;
```

With no network, `verify_session` succeeds without checking anything. So we look at `account.is_offline()` too, and
print `not checked (offline)` instead of claiming that the session is active.

## Signing out

```rust title="src/session.rs"
        account.sign_out(forget_device, CancelToken::new()).await?;
        self.host.store.delete(ISSUER_KEY).await?;
```

`sign_out` ends the session on the server, then clears the cache and the stored token here. It clears this device even
when the server can't be reached. In that case the server still has a session listed, which you can revoke from
another device.

The Secret Key stays unless you pass `--forget`. Keep it on your own laptop, and forget it on a machine you're giving
back.

## Testing without a server

Because the core does all its work through the Host, a test can swap in a different one. The core's repo has a test kit
with in-memory account and sync servers, and the prompts are a trait, so a test can type the answers:

```rust title="tests/session.rs"
async fn a_trusted_device_asks_only_for_the_password() {
    let w = world().await;
    w.first_login().await;
    assert_eq!(w.run().logout(false).await.unwrap().as_deref(), Some(EMAIL));
    assert_eq!(w.run().status().await.unwrap(), None);

    let again = Script::new(&[PASSWORD]);
    w.login(&again).await.unwrap();
    assert_eq!(again.asked(), ["Password"]);
```

Each `w.run()` is a new `Session` on the same store and cache, which is as close to "a new process on the same laptop"
as a test gets. The real protocol runs underneath. There are tests for two-step codes, working offline and a session
revoked elsewhere, and together they take less than a second.

## Try it

```console
$ git clone https://github.com/openvireo/ov-creds && cd ov-creds
$ git checkout part-1
$ cargo install --path . --locked
$ ov-creds login you@example.com
```

Your Secret Key is in the Emergency Kit you saved when you signed up. You can also find it in the settings of any
OpenVireo app where you're signed in.

Now look at what it left behind. On macOS, search for `ov-creds` in Keychain Access. On Linux, Seahorse shows the same
items. There's a session, a Secret Key, a device id and the server's address, and no password.

:::tip
If you change the code and rebuild it, macOS may ask whether the new binary can use the old one's keychain items. It
no longer recognises the program, which is the keychain doing its job. Choose **Always Allow**, or run
`ov-creds logout --forget` before you rebuild.
:::

## What's next

We can sign in, but we haven't opened a vault yet. In Part 2 we'll write `git-credential-openvireo`, store a token in a
vault and have `git push` pick it up by itself.

Part 2 isn't out yet. Until then, the [vaults and sharing guide](/sdk/guides/vaults-and-sharing/) shows how to open a
vault and read an entry, with a Rust tab, and you have an `Account` to try it on. The [Rust API reference](/reference/rust/) covers everything else.
