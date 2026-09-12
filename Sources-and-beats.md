# Sources and beats

A **beat** is a subject the paper covers. A **source** is somewhere a beat watches for
things happening. Between editions the wire polls your sources, and each beat forms a
provisional story out of what turned up.

You do not need beats at all to use Late Edition. Typing a brief into the box and pressing
send works on its own. Beats are what turn it from a thing you ask into a paper that arrives.

Beats live in `newsroom/beats/*.yaml`. A new newsroom ships with two, and they are worth
reading before you write your own.

## What a beat looks like

```yaml
id: the_codebase
name: "The Codebase"
reporter: "Sam Vance"
angles: 2
mix_providers: false
sources:
  - id: this_repo
    type: git_local
    path: "."
    max: 20
```

| Field | What it does |
| --- | --- |
| `id`, `name` | The beat's identifier and its printed name |
| `reporter` | Who is bylined on it |
| `angles` | How many independent reporters are commissioned per story. Set it to 2 and where they disagree the paper runs **Competing Takes** rather than quietly picking one. |
| `mix_providers` | With `angles: 2` and two providers configured, have **different models** file the two angles. This is the most interesting setting in the file. |
| `sources` | Where to look |
| `max_findings` | How deep research is allowed to dig. Six by default. |
| `research` | Set to 1 to make this beat always dig, rather than only when briefed. |

## The six source types

| Type | What it watches |
| --- | --- |
| `rss` | Any feed |
| `git_local` | Commits in a repository on your disk |
| `github` | A repository's activity over the GitHub API |
| `web_diff` | Fetches a page and reports what changed since last time |
| `folder` | Files appearing or changing in a directory |
| `ics` | Calendar events |

Each source takes an `id`, a `type`, its own address field (`url`, `path`, `repo`), and an
optional `max`.

## Tripwires

A beat can carry tripwires. Between editions, `late-edition watch` polls its sources and
fires a one-story **Late Extra** the moment a signal trips one.

```yaml
tripwires:
  - match: "security"
    label: "Security"
  - match: "outage|breach|incident"
    regex: true
```

`match` is a case-insensitive keyword unless you add `regex: true`.

## Standing assignments

`newsroom/assignments/*.yaml` holds stories that run on a cadence and build on their own
past coverage, rather than starting cold each time. A new newsroom ships with
`competitor-watch.yaml` as a worked example. Assignments read from the morgue, so a running
story accumulates instead of repeating itself.

## Research depth

Beside the brief box there is a **Research depth** control, and it is the single biggest
lever on what an edition costs. Research browses, which makes it by far the most expensive
stage. Standard is about six sources. Turning it down makes a faster, cheaper, thinner
paper; turning it up does the opposite. See [Cost and models](Cost-and-models).
