# Setting up an agent

This is the step that stops people, so it is worth being blunt about what is going on.

**Late Edition runs no AI itself.** It has no model, no API key of its own, and no account
to sign up for. Every desk shells out to an agent that is already installed on your machine
and already signed in. That is why an edition costs you nothing beyond the subscription you
already have, and it is why the app cannot do anything at all until one agent is working.

Open **Settings** in the app and the Setup panel lists every agent it knows about, whether
each one is installed, whether it is signed in, and what it would cost. Each has its own
instructions, a command you can copy, and a button that opens a terminal already sitting in
the right folder.

![The Setup panel](https://raw.githubusercontent.com/david-crabtree/late-edition/main/docs/media/setup.png)

## Claude Code is the one that is proven

Of the six adapters, **Claude Code is the only one confirmed end to end.** Real editions,
filed on a real subscription. Start here unless you have a reason not to.

It needs a **Claude Pro, Max, Team or Console account**. The free plan does not include
Claude Code, and no amount of configuring will get around that.

### Install it

macOS and Linux:

```
curl -fsSL https://claude.ai/install.sh | bash
```

Windows:

```
curl -fsSL https://claude.ai/install.cmd -o install.cmd && install.cmd
```

### Put it where your shell can find it

The installer puts Claude Code in `~/.local/bin`, which on many systems is not on your
`PATH`. Its own output tells you this and it is very easy to miss. If `claude --version`
already answers, skip this. Windows does it for you.

macOS:

```
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc && source ~/.zshrc
```

Linux:

```
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc && source ~/.bashrc
```

### Sign in

```
claude auth login
```

This opens a browser, you log in to your Claude account, and you come back. Late Edition
never sees a password, a token or a key. It asks the `claude` command to do work and reads
what comes back.

Then reopen Setup. The panel should show Claude Code installed and signed in.

## The others

All five are fully written: a real implementation that spawns the command or calls the API,
parses the response and reports its own errors. **None is a stub.** What none of them has is
a confirmed run against a live install, which is a statement about our evidence rather than
about the code.

| | |
| --- | --- |
| **Codex CLI** | `codex exec --json` |
| **Gemini CLI** | `gemini -p --output-format json`. Can browse. |
| **OpenCode** | `opencode run --quiet`. Model names take the form `provider/model`. |
| **Ollama** | HTTP to `localhost:11434`. Local models, no cost, cannot browse. Reports the models you actually have installed. |
| **Direct API** | OpenAI or Anthropic shaped. The key is read from the `LATE_EDITION_API_KEY` environment variable and the app never holds it. |

If you get one of these working, please say so in an
[issue](https://github.com/david-crabtree/late-edition/issues) or on
[Discord](https://discord.gg/kmr8wqKJJj) so the documentation can stop hedging.

## Why the app cannot see an agent you know is installed

Almost always the `PATH`.

An app opened from the Dock on macOS, or from Finder, inherits a minimal environment:
roughly `/usr/bin:/bin:/usr/sbin:/sbin`. Not `~/.local/bin`, where Claude Code installs
itself. Not Homebrew. So you can install an agent, sign in, watch it answer in your own
terminal, and the app will still say it is not installed, because from where the app is
standing it genuinely is not there.

Late Edition repairs this at startup: it asks your login shell what its `PATH` is and adds
the well-known install locations that exist. **About** shows what it had to add. If a
provider still will not detect, that panel is the first place to look.

## Which desk gets which agent

Providers are configured **per desk**, not globally, so a newsroom can put a cheap model on
research and a strong one on the editor. See [Cost and models](Cost-and-models).
