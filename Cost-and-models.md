# Cost and models

Late Edition spends nothing of its own. It spends whatever your agent spends, on the plan
you already pay for. What it gives you is control over **which desk gets which model**, and
that is where the real difference is.

## Providers are set per desk

`newsroom/staff.yaml` assigns a provider and a model to each desk independently. Desks start
`unset`, and **a desk with no agent stops the run** rather than quietly filling the paper
with invented copy.

## The recipe that works

Research is by far the most expensive stage, because it browses. The managing editor sets
the whole paper's judgement, so it is the one place a strong model earns its cost. Everything
else sits in between.

```yaml
managing_editor: { provider: claude, model: opus }

researchers:
  default: { provider: claude, model: haiku }

reporters:
  default: { provider: claude, model: sonnet }

writers:
  default: { provider: claude, model: sonnet }

copy_desk: { provider: claude, model: haiku }
photo_desk: { provider: claude, model: haiku }
```

Strong model on the desk that makes the call. Cheap model on the token-hungry researcher and
on the copy desk, which is strict but mechanical. Mid-range in between.

This only works if you run **without** `--provider`. That flag forces one provider across
every desk and drops the per-desk models entirely.

## The other levers

| | |
| --- | --- |
| **Research depth** | Beside the brief box. The biggest single lever on cost. Standard is about six sources. |
| **`edition.token_cap`** | In `config.yaml`. A ceiling for the whole edition. |
| **Budget per staffer** | The slider under the staff roster, with a `+100k` button per desk when one needs more room. |
| **`angles`** | Two reporters per story cost roughly twice one. Worth it when disagreement matters; not otherwise. |
| **Picture desk** | Off by default. It writes a shot list, a caption and alt text, and makes no image. |

## Reading the meter

The readout under the newsroom shows what an edition has spent as it spends it, and it
separates the numbers that matter:

```
458k tokens · 3 models (15k written · 54 fresh · 319k from cache · 124k into cache)
· on your plan's allowance, not billed per use
```

Cached reads are much cheaper than fresh input, so a run that looks enormous by raw token
count is often mostly cache. The four figures are counted separately because adding them
together tells you nothing useful.

## Local models cost nothing at all

Ollama runs models on your own machine, so an edition costs electricity and nothing else.
The trade is that it cannot browse, which makes it a poor fit for the researcher and a
reasonable one for the copy desk. Ollama is written and detected but has not been confirmed
against a live install.
