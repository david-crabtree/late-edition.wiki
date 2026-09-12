# The eleven papers

Beside the brief box there is a button that usually reads **The house paper**. It opens the
picker, and it is the single most useful control in the app.

The same reporting, the same sources and the same research can be filed eleven different
ways. This is not a tone slider applied to finished text. The choice reaches the **reporter**
and the **editor** as well as the writer, so what the desk decides to lead on moves with it,
not only how the sentences read.

What it never touches is the research. The digging is identical whichever paper you pick, so
two papers on the same brief are two readings of one body of evidence, not two different
investigations.

![The paper picker](https://raw.githubusercontent.com/david-crabtree/late-edition/main/docs/media/papers.png)

## The papers

| | |
| --- | --- |
| **The house paper** | Your own `style.md`, whatever you have made of it. Out of the box that is a 1940s wire desk: terse, dry, unimpressed, and allergic to hype. Edit the file and every desk follows it on the next run. |
| **The Moon** | A red-top. Leads on whoever the story lands on rather than the institution it came out of, puts the price in the opening line, and runs eight or nine very short paragraphs. Blunt but never sneering, and it still cannot print a word the sources do not carry. |
| **The Chronicle** | A broadsheet. Leads on what the news means rather than only on what happened, and will spend a paragraph establishing that if the story needs it. Careful attribution, room for a real clause, and no jokes. |
| **The Ledger** | A business daily. Nothing runs without a figure attached to it. Says who gains and who pays inside the first third, compares against prior numbers rather than against feelings, and says plainly when no figure is public. |
| **Continental Wire** | Agency copy. The most consequential verified fact first, then each paragraph less essential than the one before, so a desk can cut it from the bottom without breaking it. No framing and no opinion; where two parties disagree both get a sentence. |

## Online

| | |
| --- | --- |
| **The Circuit** | A technology site, written for someone who already knows the field. Explains the mechanism rather than the announcement, treats a vendor claim as where the reporting starts, and is plain about what is still unreleased or unknown. |
| **Blog post** | A post by someone who went and found this out and is now saving you the trip. Opens on the specific thing that made it worth writing, carries a view that comes out of the facts, and ends on what it costs you. |
| **Newsletter / RSS blurb** | One or two tight paragraphs that stand on their own in a feed reader. Every sentence carries something you could act on or repeat. No preamble and no sign-off. |

## Social

| | |
| --- | --- |
| **LinkedIn post** | First person, plain professional English, with the most surprising concrete fact in the opening line. No hashtags, no engagement bait, nothing thrilled to share. Sources listed underneath rather than footnoted through the prose. |
| **Reddit post** | Conversational and direct, and explicit about which parts are well sourced and which are thin. On Reddit that candour is what keeps a post standing. No marketing register, no sign-off, sources at the end. |

## Plain

| | |
| --- | --- |
| **Plain brief** | No voice at all. Bullet points, one fact each, ordered by how well each one stands up. For when you want the findings and nothing wrapped around them. |

## What changes with the paper

Three things move, and one thing does not.

- **The angle.** The reporter is told what an outlet of this kind leads on. The Ledger looks
  for who gains and who pays; the Moon looks for the person it happened to.
- **The headline.** The editor is told how that paper writes one. No rhetorical questions on
  Reddit, no clickbait anywhere.
- **The shape.** Paragraph length, total length, and whether the piece is built to be cut
  from the bottom.
- **The citations.** A newspaper gets footnotes. A LinkedIn post gets a list underneath,
  because footnote markers through the prose of a social post look absurd.

What does not change is the sourcing rule. Every paper, including the red-top, can only
print what the research actually turned up. See
[How a story is made](How-a-story-is-made).

Only the newspaper formats render as a front page. The online, social and plain formats are
rendered as posts, because wrapping a LinkedIn post in a masthead would be daft.

## Length

Beside the picker there is a length control: **Short**, **Standard**, **Long**. It is
relative to that paper's natural shape, so Long on a newsletter is still a newsletter.

## Making the house paper your own

The house paper reads from `newsroom/style.md`. It is an ordinary Markdown file describing
how you want copy to sound, and every desk follows it on the next run. If you want one
consistent voice that is yours rather than a pastiche, this is where it lives. See
[Configuring the newsroom](Configuring-the-newsroom).
