# Force-Structure Signature (FSS)

A portable thinking skill for AI agents. It reframes any problem, decision, or stuck situation as a graph of **forces and configuration** — stripped of surface topic — finds **structural twins** in unrelated fields (biology, history, physics…), and proposes moves drawn from **classical strategy**. Industry and jargon are ignored; only the shape matters.

## Why
Surface similarity misleads. Two problems that look unrelated often share the same force structure — and the escape one field found can transfer to the other. FSS makes an AI reason on that structure, then explain it in plain language.

## Install
Drop the folder into your agent's skills directory, e.g.:

```
~/.claude/skills/force-structure/
```

It fires on its own when you bring a stuck point, a hard decision, a "what is really going on here", or ask for cross-domain analogies.

## Structure

```
force-structure/
  SKILL.md            the procedure (loaded on demand)
  reference/
    fss-spec.md       the full standard: primitives, lattices, conformance
  LICENSE
```

## How it answers
By default it shows its thinking in plain everyday language: one picture for the structure, the cross-domain twins as short stories, then the move and why it works. Ask it to **show the machinery** for the technical force graph; ask for a **TL;DR** to collapse to just the move.

## The standard
The method is the spec, not any one model. See `reference/fss-spec.md`. Engines (LLMs) are disposable; the spec is anchored in cognitive science and classical strategy so it outlives them. An ontology *preset* can extend the vocabulary without changing the method.

## License
MIT.
