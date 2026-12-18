# mailhop

Mail from a Unix shell account, read on a Mac as plain text. New mail hops from
the mail host to the Mac over SSH, so it takes no space on the host. HTML is
turned into text, MIME clutter is hidden, and pictures are drawn in the
terminal. Replies and new messages are written on the host in nano, with
US-English spell check, and sent by the host's own mail system.

| Command                         | What it does                                                   |
|---------------------------------|----------------------------------------------------------------|
| `mailhop`                       | fetch new mail, then list the inbox                            |
| `mailhop fetch`                 | move new mail (and copies of sent mail) to the Mac             |
| `mailhop list [sent\|old]`      | list the mail on the Mac, newest first; `*` marks unread       |
| `mailhop read [sent\|old]`      | fetch, show the oldest unseen message, list the rest; again for the next |
| `mailhop read N [sent\|old]`    | show message N again                                           |
| `mailhop save N [sent\|old]`    | save message N's attachments to `~/Downloads`                  |
| `mailhop view N [K]`            | draw N's pictures in the terminal, scaled to its width (chafa) |
| `mailhop view N --preview`      | open N's pictures full size in Preview                         |
| `mailhop reply N`               | reply to message N                                             |
| `mailhop send [ADDRESS]`        | write a new message                                            |
| `mailhop open`                  | open NeoMutt on the mail host itself                           |
| `mailhop setup USER@HOST "Name"`| say which host and who you are (once)                          |
| `mailhop install`               | copy `remote/` to `~/.config/mailhop/` on the mail host        |

## Before you start

**The mail host** is a Unix machine where you have a shell account and your mail
is delivered to a local mailbox (`$MAIL`). It needs:

- `perl` (for `mailhop-take`, which moves mail off the host safely), `openssl`
  (checksums), and a `/usr/sbin/sendmail` that can send your mail out;
- `neomutt`, `nano`, `aspell` with an English dictionary, and `w3m`;
- a UTF-8 locale (`en_US.UTF-8`).

On a public-access Unix system, some of these may come only with a paid
membership level. On SDF, for example, Perl comes with ARPA membership, and
mailhop was built and tested on an ARPA account.

**The Mac** needs:

1. **A working SSH terminal** (Terminal, iTerm2, WezTerm or kitty) that already
   logs you in to the mail host with a key, without a password prompt:

   ```
   ssh-keygen -t ed25519                      # if you have no key yet
   ssh-copy-id you@mail.example.org           # puts the public key on the host (asks for the password once)
   ssh you@mail.example.org true && echo ok   # must print ok without asking for a password
   ```

   Give the key a passphrase and keep it in the macOS Keychain
   (`ssh-add --apple-use-keychain ~/.ssh/id_ed25519`): mailhop uses that key
   to read and send your mail.
2. **Python 3.** `/usr/bin/python3` is part of Apple's Command Line Tools
   (`xcode-select --install`). No packages are needed.
3. **Optional, from Homebrew:** `brew install lynx chafa`. Lynx turns HTML mail
   into text (without it, a simpler built-in converter is used); chafa draws
   pictures in the terminal (without it, use `view N --preview`).

Then, once:

```
ln -s "$PWD/mailhop" ~/.local/bin/mailhop        # any folder on your PATH
mailhop setup you@mail.example.org "Your Name"   # writes ~/.config/mailhop/config
mailhop install                                  # copies remote/ to the host
```

`~/.config/mailhop/config` holds your host, name and From address, and
optionally `store = ~/Mail/somewhere` for where mail is kept. It stays on the
Mac and out of the repository.

## How a fetch keeps mail safe

1. On the host, `mailhop-take` locks the inbox the way mail delivery does (a
   `.lock` file and `flock`), appends it to an outbox, syncs it to disk, checks
   that every byte arrived, and only then empties the inbox in place.
2. The Mac downloads the outbox and checks its SHA-256 against the host's.
3. Each message is saved as its own `.eml` file, and the raw download is kept in
   `raw/`.
4. Only then is the outbox on the host deleted, and only if it is still exactly
   what was downloaded. If any step fails, the mail stays on the host and the
   next fetch tries again; a message already on the Mac is never saved twice.

## Writing

`reply` and `send` open the message in nano on the host, with the headers at the
top. **Ctrl-T** checks spelling, the Subject line included. **Ctrl-O**,
**Enter**, **Ctrl-X** saves and goes to the send screen, where **i** checks
spelling again, **a** attaches a file on the host, **y** sends, and **q** gives
up. A reply goes to the sender only. To include everyone, copy the `Cc` from
`mailhop read N` into the draft.

## Where things are

- On the Mac: `~/Mail/mailhop/` (`inbox`, `sent`, `old`, `raw`), readable only by
  you. `old` holds what elm and `mail` saved in `~/mbox` on the host after you
  read it there; each fetch moves any more of it.
- On the host: `~/.config/mailhop/` (settings, `mailhop-take`, and sent copies
  until the next fetch).

Numbers stay as the last `mailhop list` showed them, even if new mail arrives in
between. Elm and `mail` on the host still work, but they will see an empty inbox
after each fetch.

## License

MIT License. Copyright (c) 2026 Paul Richeson <paulr@sdf.org>. See `LICENSE`.
