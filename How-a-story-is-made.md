# How a story is made

A run moves through twelve stages. State is written to disk after every one, so a run that
is interrupted can be picked up where it stopped rather than started again.

```
WIRE → ASSIGN → TRIAGE → RESEARCH → REPORT → ANGLES
     → CALL → WRITE → CHECK → PROOF → PRESS → DONE
```

## The stages

**WIRE** polls every source you have configured and forms one provisional story per beat.
If you typed a brief instead, that brief is the story.

**ASSIGN** hands each story to the desks that will work it.

**TRIAGE** is the Chief deciding whether your brief is clear enough to run on. If it is not,
the run stops and asks you, rather than guessing and wasting the rest of the pipeline on a
misreading.

**RESEARCH** gathers sourced findings. Every finding becomes a **signal with an id**, and
that id is the thing that makes the rest of the process honest. Research is by far the most
expensive stage, because it browses.

**REPORT** commissions one to three reporters per story. A desk that does not trust its own
reporting can stop here and ask whether to dig again instead of filing something thin.

**ANGLES** and **CALL** are the editor choosing a line. Where reporters genuinely disagree,
the edition runs **Competing Takes** and prints both, rather than silently averaging them
into a mush that represents nobody's reporting.

**WRITE** turns the chosen angle into copy in the voice of the paper you picked. The picture
desk runs here too, when you have switched it on: it writes a shot list, a caption and alt
text. It does not make an image.

**CHECK** is the copy desk. Every claim in the copy has to resolve to a real cited signal.
Anything that does not is cut, and listed under **Corrections** at the foot of the piece.

**PROOF** and **PRESS** assemble and render the paper.

![The staff, mid-run](https://raw.githubusercontent.com/david-crabtree/late-edition/main/docs/media/staff.png)

## Why a citation cannot be invented

This is the part worth understanding, because it is what separates the output from a
confident essay.

An agent does not write a footnote. It cites by writing a source's **literal signal id** —
an identifier the researcher created when it actually found that source. At render time,
only real ids become footnotes. Invented markers, the `[1]` and `[#3]` a language model will
happily produce, are scrubbed by the renderer before anything reaches the page.

The consequence: **a story cannot cite a source the researcher never found.** Not "is
unlikely to". Cannot. The id would not resolve, and the marker would not survive rendering.

Two other things follow from the same design:

- **A desk with no agent stops the run.** Desks start unset. An empty one halts and names
  itself, rather than quietly filling the paper with invented copy.
- **Every rendered edition carries a notice** saying it is machine-produced, not journalism,
  and to check the sources. It is written into the file, not just shown on screen, so it
  survives being pasted into a blog or an email.

## Stopping and steering

Three places a run will stop and ask you something, all of them deliberate:

- **The Chief asks a question** when a brief is ambiguous.
- **A reporter is not sure** and asks whether to dig again or file what it has.
- **The copy desk cannot stand something up**, so it goes under Corrections and you can see
  precisely what did not survive.

There is a **Stop the desk** button during a run, and a **spike** for a story you do not
want. Nothing restarts itself and nothing publishes on its own.

## Everything is a file

Every artefact of a run is plain Markdown, JSON and YAML in a folder you can open, grep,
back up and commit. There is no database and no proprietary format. If you want to know why
a paragraph says what it says, the reporting that produced it is on disk next to it.

The **morgue** is a searchable archive of past editions, and new stories link back into it,
so a running story accumulates rather than repeating itself.
