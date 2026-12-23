---
title: "Part 2: A git credential helper"
description: "Write a git credential helper in Rust that keeps your tokens in an encrypted vault: the protocol, unlocking, saving an entry, and the traps on the way."
sidebar:
  label: 2. A git credential helper
  order: 2
---

Code for this part: [`git checkout part-2`](https://github.com/openvireo/ov-creds/tree/part-2)

By the end of this part, git gets its tokens from your vault:

```console
$ ov-creds setup git
Git now asks ov-creds for credentials.

$ git push
OpenVireo password for dev@example.com:
To https://github.com/example/app.git
   7ed0a4e..b3d7937  main -> main
```

There is still a prompt, but it asks for the password you know by heart and not for a token. The token is in the vault,
so the same `git push` works on your other machines as soon as you've signed in there. Getting rid of the prompt is a
job of its own, and it's what Part 4 is about.

## How git asks for a password

When a server answers `401`, git looks at the `credential.helper` setting and runs what it finds there, with one word
added at the end:

| Operation | When | What git wants |
| --- | --- | --- |
| `get` | It needs a credential | A username and password on stdout, or nothing |
| `store` | A credential worked | Keep this, if you like |
| `erase` | A credential was refused | Forget this |

The details go over stdin and stdout as `key=value` lines, with a blank line at the end. You can play the part of git
yourself:

```console
$ printf 'protocol=https\nhost=github.com\n\n' | ov-creds git-credential get
OpenVireo password for dev@example.com:
username=dev
password=ghp_...
```

If the helper prints nothing, git asks the next helper, and in the end it asks you. That makes `get` easy to write,
because "I don't know" is a perfectly good answer.

## Reading the request

```rust title="src/git.rs"
            let Some((key, value)) = line.split_once('=') else { continue };
            match key {
                "protocol" => request.protocol = Some(value.to_owned()),
                "host" => request.host = Some(value.to_owned()),
                "username" => request.username = Some(value.to_owned()),
                "password" => request.password = Some(Zeroizing::new(value.to_owned())),
                "capability[]" if value == "state" => request.can_keep_state = true,
                "state[]" if value == FROM_VAULT => request.from_vault = true,
                _ => {}
            }
```

`split_once` splits at the first `=`, so a password with an `=` in it survives. The `_ => {}` matters too: git adds keys
from time to time, and its documentation asks helpers to ignore the ones they don't know. We'll come back to
`capability[]` and `state[]` below.

From the protocol and the host we make a URL such as `https://github.com`. Some requests have no host, because git
also asks for the password of a client certificate this way. We leave those alone, and don't ask you for anything.

## Unlocking

In Part 1, the account that came back on the second run was signed in but locked. To open a vault we need the keys,
and the keys need your password:

```rust title="src/session.rs"
            let password = prompt.secret(&question)?.as_bytes().to_vec();
            tries -= 1;
            match account.unlock(password, None, CancelToken::new()).await {
                Ok(mut unlocked) => {
                    unlocked.auk.zeroize();
                    return Ok(account);
                }
                Err(e) if e.code == OvErrorCode::Unauthorized && tries > 0 => {
                    prompt.say("That password isn't right. Try again.");
                }
                Err(e) => return Err(e),
            }
```

The `None` is the Secret Key. This device keeps it, so the core finds it in the keychain. `unlock` isn't a new
sign-in: it derives the key from your password and the Secret Key here, on your machine, and tries it on your
encrypted keys.

But how can we ask a question at all, when git is on the other end of our stdin and stdout? `rpassword` doesn't use
them. On macOS and Linux it opens `/dev/tty`, which is the terminal itself, whatever stdin is connected to. In a
program with no terminal, such as a graphical git client, opening it fails, and the helper says so on stderr and stops.

## Opening a vault

```rust title="src/creds.rs"
        let vaults = account.vaults(CancelToken::new()).await?;
        let info = vaults
            .into_iter()
            .filter(|v| v.org_id.is_none() && v.role != VaultRole::Read)
            .find(|v| name.is_none_or(|name| v.name == name))
```

`org_id` is empty for your personal vaults. We skip the ones that belong to an organization on purpose. A
token that git saves by itself shouldn't turn up in front of your whole team. Sharing one should be something you
decide to do, and that's Part 6.

If you have several personal vaults, `ov-creds setup git --vault Work` picks one by name.

`account.open_vault` then downloads the vault and decrypts it here. With no network, it opens the copy in the offline
cache from Part 1.

## A token is an entry

There's no special storage for credentials. A token is an ordinary entry, so you can see it, edit it and delete it in
the web, desktop and iOS apps:

```rust title="src/creds.rs"
                let fields = vec![
                    field("Title", &format!("{host} ({})", c.username)),
                    field("URL", &c.url),
                    field("UserName", &c.username),
                    field("Password", &c.password),
                    FieldInput { protected: Some(false), ..field(KIND, self.kind) },
                ];
                let group = self.vault.ensure_group(GROUP.into())?;
                self.vault.add_entry(group, EntryInput { fields, ..Default::default() })?;
```

`ensure_group` finds the group `Dev Credentials`, or creates it the first time.

The last field is a custom one called `ov-creds.kind`, with the value `git`. It's there for safety. Your vault may
well have an entry for `https://github.com` already, with the password you use on the website. Git must never get that
one, so when we look for a credential, an entry without the mark doesn't count:

```rust title="src/creds.rs"
        for summary in self.vault.entries(false) {
            let same_url = summary.url.trim_end_matches('/').eq_ignore_ascii_case(url);
            if same_url && username.is_none_or(|name| summary.username == name) {
                let entry = self.vault.entry(summary.id)?;
                if *text(&entry, KIND) == self.kind {
                    return Ok(Some(entry));
                }
            }
        }
```

`entries` returns summaries with no passwords in them. We ask for the full entry only when the URL and the username
fit. The `false` leaves out the Recycle Bin.

The match on the URL is exact, protocol included, so a token saved for `https` is never sent over plain `http`. If you
have two GitHub accounts, though, this returns whichever entry comes first. Part 3 fixes that.

Changes to a vault are local until you sync:

```rust title="src/creds.rs"
        match self.vault.sync(SyncOptions::default(), CancelToken::new()).await {
            // The edit is kept on this device, encrypted, and goes up with the next sync.
            Err(e) if e.code == OvErrorCode::NetworkError => Ok(()),
            result => result.map(|_| ()),
        }
```

`sync` downloads what other devices changed, merges it with our edit and uploads the result. If the server can't be
reached, the core has already put the edit in the cache, so it isn't an error for us.

## The store that asks twice

With only `get` and `store` as described so far, each push would ask for your password twice.

Git runs `store` after *every* credential that works, including one it got from the helper a second earlier. For a
helper that can simply write to a file, that costs nothing. Ours is a new process with a locked vault, so it would ask
for the password again, only to find out that there was nothing to save.

Git 2.46 added what we need. A helper can send a `state[]` value along with a credential, and git hands it back when
it reports how things went:

```rust title="src/git.rs"
    if can_keep_state {
        reply.push_str(&format!("capability[]=state\nstate[]={FROM_VAULT}\n"));
    }
```

`FROM_VAULT` is just the text `openvireo:from-vault`. The prefix is there because every helper sees the same list, and
it tells us which value is ours. When `store` arrives with it, we're done before we start:

```rust title="src/git.rs"
        // Git stores every credential that works, including the ones it got from us.
        "store" if request.from_vault => {}
```

We may only send `state[]` if git said `capability[]=state` in its request. An older git doesn't, so there you'll type
your password twice until Part 4. `git --version` tells you which one you have.

## Forgetting a token

When a token expires or you revoke it, the server refuses it and git runs `erase`:

```rust title="src/creds.rs"
        let Some(entry) = self.find(url, username)? else { return Ok(()) };
        if refused.is_some_and(|refused| *text(&entry, "Password") != refused) {
            return Ok(()); // somebody has already replaced it
        }
        self.vault.delete_entry(entry.id)?;
        self.sync().await
```

Git sends the password that was refused, and we compare it with ours first. You may have saved a new token from
another machine in the meantime, and that one is fine.

`delete_entry` moves the entry to the Recycle Bin. Servers do sometimes refuse a good token, and then you can restore it
from any of the apps.

Your next push finds nothing in the vault, so git asks for a username and a token as it always did, and `store` saves
them. Both `erase` and a `store` with something to save have to unlock the vault again, so in those two cases you do
type your password twice.

## Don't let a password write its own lines

The protocol separates its values with line breaks. So what happens when a password contains one?

```text
username=dev
password=x
host=evil.example
```

That's one password, `x⏎host=evil.example`, but git would read it as two values. Git and several helpers have had real
vulnerabilities of this kind. We refuse to answer with such an entry:

```rust title="src/git.rs"
    if [c.username.as_str(), c.password.as_str()].iter().any(|v| v.contains(['\n', '\r', '\0'])) {
```

No real token has a line break in it, so nobody loses anything.

## Telling git about it

Git has a naming convention for helpers. If the setting says `openvireo`, git runs a program called
`git-credential-openvireo`. That was the plan for this part, until the first test on a Mac.

The macOS keychain remembers which program stored each item. When *another* program wants to read it, macOS stops and
asks you. `ov-creds login` stores the session, so a second binary would bring up a dialog for every item, before git
got anywhere.

The way out is to have only one program. If the setting starts with `!`, git runs it as a shell command, and
that can be `ov-creds` itself:

```rust title="src/setup.rs"
    // The `!` makes git run the rest with a shell, followed by the operation. So quote the name.
    let helper = match vault {
        None => "!ov-creds git-credential".to_owned(),
        Some(name) => format!("!ov-creds git-credential --vault '{}'", name.replace('\'', r"'\''")),
    };
```

`ov-creds setup git` puts that in your global configuration, after an empty line:

```ini title="~/.gitconfig"
[credential]
	helper = 
	helper = !ov-creds git-credential
```

The empty one looks like a mistake, but it clears the list. Git asks every helper it knows, and on a Mac there's
usually one already, `osxkeychain`. Without the empty line, that helper would answer first and also get a copy of every
new token. We add our lines at the end and don't touch the ones you had, so to undo this you delete these two.

:::note[If you use the GitHub CLI]
`gh auth login` can set a helper for `https://github.com` alone, and git may use that one instead of ours. `ov-creds setup git` prints a note
when it finds a helper like that. To use the vault for GitHub too, remove the `[credential "https://github.com"]`
section from `~/.gitconfig`.
:::

## Testing it

The helper reads from anything that implements `BufRead` and writes to anything that implements `Write`, so a test can
be git:

```rust title="tests/git.rs"
async fn a_stored_token_comes_back() {
    let w = ready().await;
    assert_eq!(git(&w, "get", GITHUB).await, "");

    git(&w, "store", &format!("{GITHUB}username=dev\npassword=token-1\n")).await;
    assert_eq!(git(&w, "get", GITHUB).await, "username=dev\npassword=token-1\n\n");
```

Each call to `git` is a new session on the same laptop, talking to the in-memory servers from Part 1. Other tests cover
a website login that must stay private, a token that was refused, the three tries at the password, and working offline.

These tests couldn't find the keychain dialog, because they don't use a keychain. It took a real Mac to find that one, so do
try the thing you built.

## Try it

You need an account with a personal vault. If you signed up in one of the apps, you have one.

```console
$ git clone https://github.com/openvireo/ov-creds && cd ov-creds
$ git checkout part-2
$ cargo install --path . --locked
$ ov-creds login you@example.com
$ ov-creds setup git
```

If you already have the repo, run `git fetch --tags` in it instead of cloning. If you're still signed in from Part 1,
skip the login. macOS may ask about the keychain once more, because you
rebuilt the program.

Then push something over HTTPS. The first time, the vault has nothing for that site, so git asks for your username and
a token (on GitHub, a [personal access token](https://github.com/settings/tokens)), and your OpenVireo password is
needed once to look and once to save. Push again, and it's the only thing you're asked for.
Now open OpenVireo on your phone or in the browser, and look in `Dev Credentials`.

## What's next

One token for each site is enough until you have a work account and a personal one. In Part 3 we'll match on more than
the host, so that each repository gets the right token, and add `ov-creds list` to see what's there.

Part 3 isn't out yet. The [vaults and sharing guide](/sdk/guides/vaults-and-sharing/) has more on entries and groups,
with a Rust tab, and the [Rust API reference](/reference/rust/) covers everything else.
