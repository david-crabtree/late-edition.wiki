# Configuring the newsroom

A newsroom is an ordinary folder. Everything in it is plain Markdown, JSON or YAML, and you
are meant to edit it.

```
newsroom/
  config.yaml          the paper itself
  staff.yaml           which agent runs which desk
  style.md             how the house paper sounds
  beats/*.yaml         what the paper covers
  assignments/*.yaml   stories that run on a cadence
  staff/*.md           reporter personas
  prompts/*.md         prompt overrides
editions/              every edition ever filed
```

## `config.yaml`

| Key | What it does |
| --- | --- |
| `paper.name`, `paper.tagline` | The masthead. Defaults to The Daily Bit. |
| `paper.timezone` | Used for edition dates |
| `schedule.daily_at` | Scheduling is not wired up yet |
| `edition.max_page_one` | How many stories can make the front |
| `edition.urgency_threshold` | How hot a signal has to be to lead |
| `edition.token_cap` | A ceiling for the whole edition |
| `distribution.*` | See [Sending editions on](Sending-editions-on) |

## `staff.yaml`

Provider and model per desk. See [Cost and models](Cost-and-models).

## `style.md`

The house voice, in plain Markdown. Describe how you want copy to sound and every desk
follows it on the next run. Out of the box it is a 1940s wire desk: terse, dry, unimpressed
and allergic to hype.

This is the file to edit if you want one consistent voice that is yours rather than a
pastiche of a real paper. It only applies to **The house paper** in the picker. The other ten
outlets carry their own instructions, deliberately. See [The eleven papers](The-eleven-papers).

## `staff/*.md`

A reporter's bio and habits, folded into that one reporter's prompt. Only one ships,
`sam-vance.md`. The rest of the cast exists in the interface but has nothing written down,
so adding a file here is how you give one of them a character.

## `prompts/*.md`

Overrides for the prompts each stage uses. There is a README in the folder. This is the
sharpest tool in the box and the easiest one to cut yourself on, because the citation
contract lives in these prompts. If you break the instruction that tells a desk to cite
literal signal ids, citations stop resolving and get scrubbed, and you get a paper with no
footnotes and no obvious reason why.

## Per install, not per newsroom

`le-config.json` lives in your app data folder and holds three things:

| | |
| --- | --- |
| `root` | Which newsroom folder is open |
| `fieldDesk` | Whether [the field desk](The-field-desk) is watching. On by default. |
| `updates.enabled` | Whether to check GitHub for a newer version. On by default. See [Privacy](Privacy). |

## More than one newsroom

Nothing stops you. "Start a new newsroom" on the first-run screen, or point `root` somewhere
else. A newsroom is self-contained, so you can keep one per subject, commit them to git, or
hand one to somebody else.

## The command line

The same newsroom drives a command line tool, which is how you would schedule a paper with
cron or Task Scheduler:

```
late-edition detect
late-edition run --brief "what changed in the spec this week"
late-edition watch
late-edition search "sample return"
```

Commands: `detect`, `init`, `run`, `distribute`, `watch`, `assignment`, `halt`, `search`,
`styles`, `help`, `version`.

Useful flags on `run`: `--provider`, `--brief`, `--resume`, `--cap`, `--research`, `--style`,
`--length`, `--answer`, `--no-clarify`, `--distribute`, `--dry-run`.
