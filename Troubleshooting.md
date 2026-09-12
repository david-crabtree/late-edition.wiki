# Troubleshooting

## The app says an agent is not installed, but it works in my terminal

Almost always the `PATH`, and it is not your fault.

An app launched from the Dock or Finder on macOS inherits a minimal environment, roughly
`/usr/bin:/bin:/usr/sbin:/sbin`. Not `~/.local/bin`, where Claude Code installs itself. Not
Homebrew. From where the app is standing, the command genuinely is not there.

Late Edition repairs this at startup by asking your login shell what its `PATH` is and adding
the well-known install locations that exist. **About** shows what it had to add. If a
provider still will not detect:

1. Check the command answers in your own terminal: `claude --version`.
2. If it does not, you need the PATH step in [Setting up an agent](Setting-up-an-agent).
3. If it does, note where it lives with `which claude`, and open an issue with that path and
   what **About** reports.

## macOS will not open the app

*"Apple cannot check it for malicious software."* The builds are ad-hoc signed but not
notarised. In Terminal:

```
xattr -cr "/Applications/Late Edition.app"
```

Or **System Settings → Privacy & Security → Open Anyway**, which appears for about an hour
after you try to open it.

**Control-clicking and choosing Open no longer works.** Apple removed that in Sequoia, and
most instructions online still tell you to use it.

## Windows blocks it

SmartScreen shows a blue panel: **More info**, then **Run anyway**.

If **Smart App Control** is on, Windows 11 may block it outright with no override offered.
Smart App Control cannot be re-enabled without reinstalling Windows, so do not turn it off on
our account. [Build from source](Building-from-source) instead.

## The run stopped and named a desk

That is the design. Desks start unset, and an empty one halts the run rather than quietly
filling the paper with invented copy. Open `newsroom/staff.yaml` and give that desk a
provider. See [Cost and models](Cost-and-models).

## The Chief asked a question instead of writing

The brief was ambiguous enough that guessing would have wasted the whole pipeline on a
misreading. Answer it and the run continues. `--no-clarify` on the command line turns it off.

## The paper has almost no footnotes

Either the research found little, or something has gone wrong with the citation contract.
Check **Corrections** first, since that lists what the copy desk cut and why. If you have
edited anything in `newsroom/prompts/`, that is the next place to look: those prompts carry
the instruction to cite literal signal ids, and a desk that stops doing that produces markers
that get scrubbed at render time.

## An edition cost far more than expected

Research browses, and it is by far the most expensive stage. Turn **Research depth** down,
set `edition.token_cap` in `config.yaml`, and put a cheap model on the researcher. The full
recipe is in [Cost and models](Cost-and-models).

Read the meter carefully before concluding anything. Cached reads are much cheaper than fresh
input, and a run that looks enormous by raw token count is often mostly cache.

## An edition stopped halfway

State is written to disk after every stage, so nothing is lost.

```
late-edition run --resume
```

## Something else

[Open an issue](https://github.com/david-crabtree/late-edition/issues) with what you did,
what happened, your platform, and what **About** reports. Or ask on
[Discord](https://discord.gg/kmr8wqKJJj).
