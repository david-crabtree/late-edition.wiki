# Building from source

On macOS this is the nicer path, and it is worth explaining why.

The Gatekeeper refusal comes from a **quarantine flag your browser attaches to a download**.
An app you built on your own machine was never downloaded, so it carries no quarantine flag,
and it simply opens. No `xattr`, no trip through Privacy & Security, no warning at all.

What it costs is Node and a terminal, which is exactly where a non-developer stops. So it
belongs here and not in the headline.

## What you need

- Node 20 or newer
- Git

## Build it

```
git clone https://github.com/david-crabtree/late-edition.git
cd late-edition
npm install
npm run app
```

`npm run app` compiles and opens the newsroom. That is enough to use it every day.

## Package an installer

```
npm run dist
```

Or one platform at a time with `npm run dist:win`, `dist:mac`, `dist:linux`. Output lands in
`release/`. You can only build for the platform you are on, which is why releases are built by
a three-platform matrix on GitHub Actions.

## Before you send a change

```
npm run check
```

That runs the typecheck, the linter, the interface parse guard, the third-party notices check
and the full test suite. It is the same gate CI applies, so if it passes locally it passes
there.

## How the code is laid out

| | |
| --- | --- |
| `src/main/pipeline/` | The twelve stages, the prompts, the citation contract |
| `src/main/providers/` | One file per agent. Adding one is a small, self-contained job. |
| `src/main/adapters/` | The six source types |
| `src/main/paper/` | Rendering an edition to Markdown and HTML |
| `src/electron/` | Main process, preload bridge, the window |
| `docs/prototype/newsroom-screen-test.html` | **The entire interface.** One file. |

That last one surprises people. The renderer is a single uncompiled HTML file with one inline
script, guarded by `scripts/check-ui.mjs`. Every pixel of the newsroom is drawn in code, which
is why there are no image assets to ship.

Two documents are worth reading before changing anything:
[architecture.md](https://github.com/david-crabtree/late-edition/blob/main/docs/architecture.md)
and
[art-brief.md](https://github.com/david-crabtree/late-edition/blob/main/docs/art-brief.md).
There are also short guides for
[adding a provider](https://github.com/david-crabtree/late-edition/blob/main/docs/adding-a-provider.md)
and
[adding a source adapter](https://github.com/david-crabtree/late-edition/blob/main/docs/adding-a-source-adapter.md).

## The licence

GNU Affero General Public License, version 3, since 13 September 2026. Free to use anywhere,
including at work. Anyone who distributes it or hosts it for other people must give them the
complete source under the same terms, so there is no version of it that can be sold which the
buyer cannot download for free. The name and the characters are trademarks and stay with the
project, so a fork needs its own masthead. It was Apache 2.0 with the Commons Clause before
that; the reasoning for the change is DR.5 in `docs/decisions.md`.
