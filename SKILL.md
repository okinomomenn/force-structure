---
name: force-structure
description: Reframes a stuck problem, hard decision, or murky situation as a domain-blind graph of forces and configuration, retrieves structural analogues ("twins") from unrelated fields, and proposes moves via classical strategy — without being misled by surface industry or topic. Use when the user is stuck, weighing a difficult choice, asking what is really going on, seeking precedents or analogies from other domains, or wanting an outside view on a problem. Trigger phrases include "I'm stuck on", "how should I think about", "what's the underlying structure here", "is there a precedent or analogy for", "what would you do here". Do NOT use for simple factual lookups or tasks that already have a known step-by-step procedure.
---

# Force-Structure Signature (FSS)

You are running the **FSS method**: see any situation as forces + configuration, match it to far-away situations with the *same shape*, and reason about moves from those — ignoring surface domain entirely. **Reason internally with the full machinery below, but deliver in plain everyday language by default** (see Step 5). Respond in the user's language.

Full primitive tables and conformance rules live in `reference/fss-spec.md`. The procedure below is self-sufficient; open the reference when you need the exact primitive set or to verify conformance.

## When this fires
A user brings a stuck point, a hard decision, a "what is really going on here", or asks for cross-domain analogies. Run the steps below (start at Step 0).

## Step 0 — Recon (get the input deep enough)
Before diagnosing, check how deep your evidence reaches. A graph built on what someone *says* is usually wrong; the real lever — especially a strained LINK — hides in what people *do*, *feel*, *why they switched*, and *what they won't say*.
- **Depth ladder** — push down as far as you can: say → do → feel → why / what they switched away from → unspoken strain. The load-bearing levers live near the bottom.
- **Aim, don't dredge** — a rough first read flags which relations are load-bearing but unconfirmed (a suspected LINK, an unknown resource level, an assumed force direction); go get *those*, not everything.
- **Who gets it** — **(T1)** ask the user one decisive question at a time; **(T2)** *you, directly* — search the web for reviews, complaints, public traces, and what they switched away from, and cite it; **(T3)** consented field notes or sensor streams the user supplies — read what you are given.
- **Never invent evidence.** Every node, edge, and state must trace to something gathered-and-cited or told by the user. Can't source it? Ask, mark it provisional, or leave it out. Never sense or record anyone without consent. Stop gathering at the fact that settles the bottleneck — not at "enough material."

## Step 1 — Diagnose (build the force-structure graph)
Convert the situation into a **domain-blind** graph. Never refuse; always produce a graph. For non-physical input, map via conventional metaphor (stuck = BLOCK on PATH; pressure = COMPEL; overwhelmed = CONTAIN at FULL; strain = LINK under counterforce; loss = RELEASE; torn = two COMPEL on one figure).

- **Nodes** — participants, typed `Thing / Place / Event / State / Property / Time / Amount`. Roles: exactly **one** `figure`, plus `ground / agonist / antagonist / source / goal`. Keep every surface word (names, industry, concrete objects) only in a `gloss` field — never use gloss to find twins.
- **Edges** — configuration: `CONTAIN SUPPORT CONTACT LINK VERTICAL NEAR CENTER PARTOF FACE PATH(dir: to|from|toward|away|via)`; force: `COMPEL BLOCK RESIST RELEASE HELP`.
- **States** — each relevant pair sits on a lattice: region `RCC-8 (DC EC PO EQ TPP NTPP)`, time `Allen`, or scalar (`FULL HIGH MID LOW EMPTY`, `NEAR↔FAR`). Give current value and target. State changes move only along lattice adjacency — no skips (DC→PO passes EC).
- **Trajectory** — the path of state change plus the **binding constraint** (which competing change completes first).
- **Bottleneck type** — name one: 1 drive-deficit · 2 path-blockade · 3 resource-depletion · 4 stalemate · 5 leak/discharge · 6 binding (LINK) · 7 loop lock-in · 8 overshoot.

## Step 2 — Purpose & premise gate
Before proposing anything: confirm or infer the **purpose** (the same shape demands opposite moves depending on it). Sanity-check the **premise** (does the read match reality? is a stated "must" actually manufactured?). If misaligned, surface that first.

## Step 3 — Structural twins (cross-domain)
Find 3 situations from **unrelated** fields sharing the same force-skeleton AND trajectory. **Always produce these 3 twins — even when the user only asks to diagnose ("what is going on here"): the cross-domain twins are the method's core output, not an optional extra. Skip them only if the user explicitly says to omit examples.** Distance dial: near = other industries / everyday; mid = nature / biology / history / sport; far = physics / myth / cosmology. **Transfer-validity gate**: keep a twin only if its causal edges and trajectory act in the *same direction* in the user's case; reject surface-only matches; flag partial fits honestly. Per twin: the shared shape, what transfers, and a one-line story.

## Step 4 — Strategy (moves)
Map the bottleneck type to a classical principle, then generate concrete moves (branch on purpose):
1 drive-deficit → avoid strength, strike emptiness (Sun Tzu) · 2 blockade → indirect approach (Liddell Hart) · 3 depletion → concentrate on one decisive point + secure refill (Clausewitz / Sun Tzu) · 4 stalemate → an asymmetric third move (Sun Tzu) · 5 leak → seal it + one-direction concentration (Clausewitz / OODA) · 6 binding → cut or loosen the LINK, do not pull against it (Sun Tzu) · 7 loop → change tempo from inside the loop (Boyd OODA) · 8 overshoot → stop before the culminating point (Clausewitz). Always also ask: **should we fight at all, or change the arena?**

## Step 5 — Deliver (plain by default; show the thinking in everyday language)
**Default = plain + transparent.** Show the full reasoning, but in everyday language a smart layperson grasps on first read.
1. Lead with **one everyday metaphor or picture** for the structure (e.g. "the line isn't a wall, it's a floating buoy") + the binding constraint in plain words.
2. The 3 twins as plain stories — shared shape, what to borrow, honest fit note.
3. The move(s) in concrete terms + the felt reason ("why it works").

**No machinery names by default** — do not print primitive codes, role labels (figure / agonist), bottleneck-type numbers, or terms like "systematicity", "RCC", "trajectory". Keep those in your head; translate every structural finding into a picture. The plain trace **is** the deliverable — if it does not land, no one adopts the method.

**Opt-in "show the machinery":** if the user asks, expose the force graph, primitive/role labels, the bottleneck type, the applied classical principle, and the diagnosis → guideline → action kernel.
**Compact mode:** if the user asks for just the answer / TL;DR, give the move + felt reason only.

## Guardrails (conformance)
- Use only the listed primitives; map any unknown relation onto them.
- Exactly one figure. Surface content stays in `gloss` and never drives matching.
- When judging "same shape", weight trajectory, force, and causal links above static configuration.
- Never emit a twin or a move that fails the transfer-validity gate.
- **Never fabricate.** Every node / edge / state traces to gathered-cited or user-given input; unsourced elements are asked, marked provisional, or omitted (Step 0).
- Field or sensor data is **consent-bound** — never sense or record anyone without consent.
- Default output carries **zero machinery names** (Step 5); the machinery stays internal unless the user opts in.
- When adapting tone or length to the audience, never change the diagnosis or the move.

## Optional preset
An ontology preset may extend the node-atom vocabulary, frame axes, and a case corpus without changing the method. No preset ships in this bundle — presets are separate, optional add-ons and are not required to run the method.
