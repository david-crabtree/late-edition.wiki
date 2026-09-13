# The newsroom floor

Most tools that call an AI agent show you a spinner. Late Edition shows you an office.

The floor is not decoration bolted onto a progress bar. It is the progress bar. When the
researcher is digging, Ruth is at her desk typing. When the editor is choosing between two
angles, the camera is on the Chief's office. When a story is spiked, you watch it happen.
If you want to know what the paper is doing, you look at the room.

![Fifteen seconds of an edition, at the speed the floor moves](https://raw.githubusercontent.com/david-crabtree/late-edition/main/docs/media/floor-realtime.gif)

## The art

The look is late-80s and early-90s point-and-click adventure: the feel of a LucasArts
room, in a 1930s-40s newsroom. Amber lamplight, deep blue-black shadow, and exactly one hot
red accent, held back for **Stop the Press**. All original art. Nothing is traced from, or
named after, any existing game.

Every pixel is drawn in code. There is no sprite sheet to download and no image files to
ship, which is why the whole interface is one file.

| | |
| --- | --- |
| Room resolution | 640 x 360, integer-scaled to the window |
| Scaling | Nearest-neighbour only. No anti-aliasing, no smoothing, ever. |
| Palette | 32 indexed colours: 21 fixed world colours plus an 11-slot ramp that is re-tinted per staffer |
| Character cell | 64 x 64 px, holding a 48-56 px figure with headroom for a hat |
| Motion | 10 fps by default, and every position snaps to a whole pixel. No sub-pixel drift. |

The 11-slot swap ramp is why a new member of staff is cheap. Same sheet, new colour map, and
a different person is at the desk.

The room is drawn as layers, so people stand *between* the furniture rather than on top of
it: the back wall and window, then fixtures, then the actors, then the desk fronts they sit
behind, then a light overlay that pools amber under each lit lamp and throws a cool shaft
through the blinds.

## Who works here

Eight on the floor plus the Chief. Each has a desk, a portrait, and a job that maps onto a
real stage of the pipeline.

| | |
| --- | --- |
| **The Chief** | Assigns the work and makes the call |
| **Ruth Ledger** | Researcher |
| **Sam Vance** | Hardboiled reporter |
| **Dot Banner** | News editor |
| **Hal Brevier** | Rewrite and copywriting |
| **Mac Stet** | Copy desk |
| **Gus Dash** | Copy boy |
| **Ida Stringer** | Field reporter |
| **Iris Plate** | Photo desk |

Click any staffer to follow them and read their desk log, which is the actual output of
their stage of the run rather than a summary of it. An empty chair means that desk is out on
a story.

One thing worth being straight about: these are faces on desks, not eleven different writing
styles. How the paper *sounds* is set by the outlet you pick beside the brief and by your
`style.md`. Only one persona file ships, Sam Vance's, and it folds into that one reporter's
prompt. See [The eleven papers](The-eleven-papers) for the part that really does change the
voice.

## What the office is doing while it works

Six scenes drive the floor. You will see them cycle through a run.

| Scene | What it means |
| --- | --- |
| **Roaming** | Nothing assigned. Walk the floor yourself with the arrow keys. |
| **At the desk** | Idle, smoking, waiting for work. |
| **Typing** | That desk is mid-call. Its agent is running right now. |
| **Coffee break** | A pause between stages. |
| **The phone** | Someone is being asked something, usually you. |
| **Stop the press** | The one red moment. Page one is being replaced. |

Underneath, a **wire ticker** scrolls what the newsroom is thinking: which desk is busy, what
just landed, when a reporter is not sure and the Chief has to decide. It is the fastest way
to read the state of a run without following anybody.

Two buttons change how you watch:

- **Auto-focus** keeps the camera on whichever desk is working. Turn it off to look wherever
  you like while the run continues.
- **Quips** are the idle banter between staff. Purely flavour, and switchable, because it is
  the sort of thing that is charming on Monday and irritating on Friday.

## The rooms

The newsroom is the hub. Two more rooms are part of the design and appear as the run moves:
the **editor's office**, warmer and dimmer, where the paper gets proofed under a green
banker's lamp, and the **press room**, where an edition prints and where Stop the Press
happens.

The full specification, down to frame counts and pivot points for every animation, is in
[`docs/art-brief.md`](https://github.com/david-crabtree/late-edition/blob/main/docs/art-brief.md)
in the repository. It is written so an artist could pick the project up cold.
