# The field desk

When an edition is filed, Ida Stringer will offer to stay on the story.

> **Want me to stay on this one?**
> I'll check the pages this story came from each time you open the app, and tell you if
> anything moves.

Say yes and she keeps the sources that story was built on under watch. Next time you open
Late Edition, anything that has changed is waiting for you.

## Why this costs nothing

**Watching involves no model at all.** The source adapters fetch the page and compare it
against what they saw last time. That is ordinary HTTP and a diff, the same machinery the
`web_diff` source type uses. No agent is invoked, no tokens are spent, and nothing is billed.

Tokens are only spent when you look at what moved and ask for a follow-up. At that point it
is a normal run, with the original edition in the morgue for it to build on.

This is the part of the app that was not in the original plan. It exists because a story is
rarely finished when it is filed, and because checking whether a page moved should not cost
the same as writing about it.

## Turning it off

The field desk is on by default. `fieldDesk` in `le-config.json` switches it off entirely.
You can also just decline the offer; nothing is watched unless you say yes to that specific
story.

## What it watches

The pages a finished story actually cited, not everything the researcher looked at. If an
edition footnotes six sources, those six are what go under watch. You can see the list in
the offer before you accept it.
