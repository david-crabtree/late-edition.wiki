# Privacy

No servers. No accounts. No analytics. No telemetry of any kind.

There is nothing to sign up for, nothing phones home, and there is no hosted component to
Late Edition at all. This is verified by absence: nothing in the source posts anywhere
except the three destinations below.

## Everything that leaves your machine

**1. The sources you configured.** If you point a beat at an RSS feed or a GitHub
repository, the app fetches it. It fetches what you asked for and nothing else.

**2. The agent you already signed into.** Desk work is handed to a command line tool or an
API endpoint you installed and authenticated yourself. Whatever that agent's own privacy
terms are, they apply, because it is that agent making the call. Late Edition never sees
your password, your token or your key, and never stores one. For the direct API provider the
key is read from an environment variable at the moment it is used.

**3. GitHub, once a day, to ask what the latest release is.** On Windows and Linux the
installer is then fetched from the same release page and held until you say install; on
macOS you are told and sent to the page. No account, no identifier, no payload, nothing
that says who asked. Turn it off with `updates.enabled: false` in `le-config.json`, which
disables the check as well as the download.

**That was four until v0.2.0.** Versions 0.1.x loaded the interface's three typefaces
from Google Fonts when the window opened, which sent your IP address to Google whether or
not you ever ran an edition. From v0.2.0 the fonts ship inside the app and the interface
is forbidden by its own content security policy from loading anything from the network.
The history is [issue #1](https://github.com/david-crabtree/late-edition/issues/1).

That is the complete list.

## What stays on disk

Everything else. Your newsroom is a folder of plain Markdown, JSON and YAML: the config, the
staff, the style, every source finding, every reporter's draft, every rendered edition. You
can open it, grep it, back it up, commit it, or delete it. Nothing is encrypted, obfuscated
or held anywhere but on your machine.

The field desk stores the pages it is watching, and the diffs it took, locally. **Checking a
watched page costs nothing and involves no model** — the adapters fetch and compare. A model
is only ever invoked when you ask for a follow-up.

## Where the files are

| | |
| --- | --- |
| **The newsroom** | Wherever you chose on first run. The default is under your app data folder. |
| **App settings** | `le-config.json` in the same app data folder: which newsroom is open, whether the field desk is on, whether updates are checked. |

## What is in a rendered edition

Every edition carries a notice, written into the file, saying it is machine-produced, not
journalism, and to check its sources before relying on it. It carries a link back to this
project so a reader who finds it pasted somewhere can tell what produced it. It does not
carry your name, your machine's name, or anything about you.
