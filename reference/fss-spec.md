---
title: FSS — Force-Structure Signature — Spec v1.0
project: 52-kendama
status: v1.0
version: '1.0'
created: '2026-05-29'
source: claude
lang: en (canonical) + ja (gloss)
supersedes:
  - FSS-spec-v0.3.md
  - FSS-spec-v0.4.md
---

<!-- GENERATED COPY — do not edit here. Source of truth: 52-kendama/FSS-spec-v1.0.md (canonical). Regenerate this file on any canonical change (DEPLOY.md no-drift rule). Packaged: 2026-05-29. -->

# FSS — Force-Structure Signature
### A model-independent standard for domain-blind structural reasoning
**Status: v1.0 (stable · validated 2026-05-29)**

> *日本語：状況を「力と配置のグラフ」に符号化し、業種を無視して構造だけで事例を引き当て（層1）、目的に照らして打ち手を選び（層2）、相手仕様で届ける（層3）ための、モデル非依存フォーマット。その手前に、入力をどこまで深く見たか＝偵察（層0）を置く。spec（核・長命）と、これを充填する LLM = engine（使い捨て）を分離する。*

This document is the **canonical English specification**. Japanese glosses (in italics) accompany each section for the maintainer; on conflict, the English normative text governs. Requirement keywords **MUST / SHOULD / MAY** are used in the RFC-2119 sense.

---

## 0. Abstract / 概要

FSS encodes any situation — emotional, relational, abstract, economic, political, bodily — as a **graph of forces and spatial configuration**, stripped of surface content. Two situations are "the same shape" when their force/configuration graphs and their trajectories align, regardless of domain. On that diagnosis, FSS layers an active strategy step and an audience-adaptive delivery step, giving the full arc of a consultant from "what is happening" to "how to move" to "how to land it." Beneath all of it sits a reconnaissance layer that governs **how deep the input data actually reaches** — because a force-skeleton is only as true as the evidence under it.

*日本語：FSS は事象を表層を剥いだ「力＋配置のグラフ」に変換する。二事象は語でなくグラフと軌道が整列すれば「同じ形」。その診断の上に能動的な戦略選択と相手仕様の伝達を重ね、「何が起きているか→どう打つか→どう届けるか」の全工程を覆う。さらにその土台に、入力がどこまで深く現場に届いたか＝偵察層を置く。力骨は土台データの深さまでしか正しくない。*

The deliverable's value is the **spec**, not any engine. Engines (LLMs) are disposable; the spec is anchored in the most stable layer available — embodied cognition and formal space/time calculi — so it outlives its implementations.

---

## 1. Design principles (durability) / 設計原則

1. **Do not invent primitives.** Harvest them from Talmy's schematic systems, Lakoff/Johnson image schemas, formal spatial/temporal calculi (RCC, Allen), and NSM indecomposability. Anchor in the least-moving stratum.
2. **Model-independent.** The spec must fill identically under any competent LLM. The engine may rot; the spec remains.
3. **Separate content from structure.** Open-class words (industry, proper nouns, concrete objects) are isolated in `gloss` and **never used in matching**.
4. **Hold state and drive separately.** Topology = state; force = drive; motion = a trajectory through state space along legal transition lattices.
5. **Minimal and composable.** A primitive is admitted only if **indecomposable under reductive paraphrase**. Decomposable notions are macros (§9).
6. **Do not invent evidence.** Every element of a skeleton MUST trace to gathered-and-cited or user-elicited data; the input's depth is tracked, not assumed (Layer 0).

*日本語：原子は発明せず普遍層から harvest／モデル非依存／開クラス語は gloss に隔離しマッチに使わない／状態と力と軌道を分離／分解不能なものだけ primitive、他は macro／証拠も発明しない＝入力の深さを追跡（層0）。*

---

## 2. Architecture / アーキテクチャ（0〜3層）

```
Layer 0  Reconnaissance (input fidelity)    how deep do we actually see   | anchor: 現場主義 / ハカる; ethnography, JTBD, passive-listening, biometrics
   ↓
Layer 1  Diagnosis (force-skeleton)         what is happening             | anchor: cognitive science (Talmy/Lakoff)
   ↓
Gate     Purpose & premise (Drucker)        for what / premises real?
   ↓
Layer 2  Strategy (classical war)           how to move (active)          | anchor: Sun Tzu / Clausewitz / Liddell Hart / Boyd
   ↓
Layer 3  Transmission (classical rhetoric)  how to land & move them       | anchor: Aristotle / Minto / Cialdini
```

A **reconnaissance layer (0)** feeds **three reasoning layers (1–3)**. Layer 0 grounds the input so the skeleton reflects the field rather than surface talk; layers 1–3 each anchor in the least-moving stratum (universal cognition, classical canon). Trendy frameworks rot; the classics — and the field itself — persist. Durability throughout.

*日本語：偵察（層0・入力忠実度）→診断（力骨）→目的・前提ゲート→戦略（兵法古典）→伝達（修辞古典）。層0は入力を現場まで接地させ、層1〜3は「最も動かない地層」に錨を打つ。*

---

# Layer 0 — Reconnaissance: input fidelity

## R1. The depth ladder / 深度の梯子
A force-skeleton is only as true as the data beneath it. Inputs stratify by depth; the signature's fidelity equals how far down the ladder its evidence reaches.

| Rung | What it captures | Typical source |
|---|---|---|
| **SAY** | stated opinion / answer | surveys, direct questions — shallow; mostly self-presentation |
| **DO** | actual behavior, traces | logs, clickstream, physical/digital residue, ethnographic observation (do ≠ say) |
| **FEEL** | non-verbal / bodily reaction | biometrics (eye-track, GSR, facial coding, EEG); most decisions form sub-verbally and resist self-report |
| **WHY / fired** | the job hired for; what was switched away from | JTBD-style "what did you turn to / fire last time" |
| **LATENT STRAIN** | unspoken dissatisfaction; the strained tie | passive listening (reviews / social / support), pain-mining |

**Principle.** Surface "SAY" input yields a surface — often wrong — skeleton. The load-bearing levers, especially a **binding LINK (§12 type 6)** such as a strained supplier–incumbent tie, live at the **bottom** rungs. A diagnosis built only from SAY MUST be flagged low-fidelity. The mirror's job is to push evidence **down** the ladder, not to stop at what is said.

*日本語：力骨は土台データの深さまでしか正しくない。SAY→DO→FEEL→WHY/乗り換え元→潜在の張り。梃子（特に律速6の張ったLINK）は下層に潜む。SAYだけの診断は低忠実度と明示。鏡の仕事は証拠を下層へ押し下げること。*

## R2. Hypothesis-directed recon / 仮説駆動の偵察
Recon is **not** blind collection. A first-pass force-graph — provisional is fine — flags **which edges are load-bearing yet unconfirmed**: a suspected LINK, an unverified resource state, an assumed force direction. Recon targets those gaps. Look-for set: **pain · field-reality (do ≠ say) · blind-spot · the switched-from · the strained tie.**

*日本語：偵察は盲目的収集でない。仮の力骨が「効くが未確認の辺」を旗立て、そこを狙う。探すもの：痛み・現場実態（言≠行）・死角・乗り換え元・張った関係。*

## R3. Acquisition tiers — who gathers / 取得階層

| Tier | Who | Methods | In FSS |
|---|---|---|---|
| **T1 Elicit** | the user, now | targeted questions surfacing DO / WHY / STRAIN | ask one decisive question at a time |
| **T2 AI-web** | the engine, directly | passive listening / review & social pain-mining, public traces / netnography, switched-from hunting | **the AI gathers and cites these itself** |
| **T3 Deep field** | consented humans / sensors | contextual observation, live interview, **ingested consented sensor streams (biometric FEEL)** | mirror emits a precise field ToDo, **or ingests the stream** |

**Consented-sensor ingestion — the "absorbing brain" model.** FSS is a reasoning core that **ingests whatever consented sensor streams it is given**; reflection depth scales with the consented sensors available. **Hard line (MUST):** sensing or recording a person without consent is surveillance and is **out of scope** — FSS neither performs nor designs non-consensual capture. Sensor kits, if ever offered, are sold to willing self-instrumenting users and remain **decoupled** from the core — one optional T3 source among many (phone, watch, glasses, study rig).

*日本語：T1 ユーザー聴取／T2 AIがwebで直接取り引用（受動傾聴・痕跡・乗り換え元）／T3 同意ある観察・面談・同意センサ列の取り込み。「吸う脳」＝同意ストリームを吸うほど深く映る。一線：無同意の計測・記録は監視＝スコープ外。キットは自己計測の希望者向けで核と疎結合（後段の選択肢の一つ）。*

## R4. No-fabrication rule / 捏造禁止
Every node, edge, and state MUST trace to **gathered-and-cited** evidence or **user-elicited** input. An element that cannot be sourced is either (a) **elicited** via T1, (b) marked `provisional` and flagged as a recon gap, or (c) omitted — **never silently invented.** Recon **stops** at the decisive fact that resolves the binding question (§5-3), not at "enough material."

*日本語：全ノード・辺・状態は「収集＋引用」か「ユーザー聴取」に遡れること。遡れぬ要素は T1聴取・provisional明示・省略のいずれか。黙って発明しない。偵察は律速を決する決定的事実で止め、「材料が十分」では止めない。*

---

# Layer 1 — Diagnosis: the Force-Structure Signature

## 3. Four-part structure / 四部構成

| Part | Role |
|---|---|
| **NODES** | Participants. Typed by existence-type + role; content isolated in `gloss`. |
| **EDGES** | Force and configuration relations. Typed, directed. |
| **STATE × TRANSITION** | Topology as a state space; force drives legal transitions. |
| **FRAME** | Perspective, attention, tense. |

## 4. EDGE primitives (sieve-passed, indecomposable only) / EDGE プリミティブ

**4-A. Configuration (10):** `CONTAIN` / `SUPPORT` / `CONTACT` / `LINK` / `VERTICAL` / `NEAR` / `CENTER` / `PARTOF` / `FACE` / `PATH` (slots `source, via?, goal`; direction `dir: to|from|toward|away|via`).

**4-B. Force dynamics (5):** `COMPEL` / `BLOCK` / `RESIST` / `RELEASE` / `HELP`. Force attributes: `tendency` (toward-motion / toward-rest), `strength` (stronger / weaker), `result` (motion / rest).

**4-C. Dynamic overlay (on any edge):** `dynamic`: static / onset / cessation / cyclic / iterative; `polarity`: +/−; `intensity`: 0–1.

*日本語：配置10＋力5＋動態オーバーレイ。名前重複（COMPULSION 等）は削除、分解可能語（COUNTERFORCE/CAUSE/GO/BE/STAY 等）は §9 macro に降格。*

## 5. STATE × TRANSITION — the heart / 状態×遷移層

**5-1. Topology is state.** Each relation pair carries a **state lattice**:

| Lattice | States | Adjacency (one legal move) |
|---|---|---|
| **Region (RCC-8)** | DC · EC · PO · EQ · TPP · NTPP (+inverses) | Canonical conceptual neighborhood: `DC–EC–PO`, `PO–{TPP, EQ}`, `TPP–{NTPP, EQ}` (+inverses). No skips. |
| **Time (Allen-13)** | before/after · meets · overlaps · starts · during · finishes · equals (+inv) | Standard interval adjacency (continuous change). |
| **Scalar** | Ordered bands; **default 5: FULL · HIGH · MID · LOW · EMPTY** (also NEAR↔FAR, big↔small); continuous `[0,1]` optional via `intensity` | Adjacent band only. |

**Principle: state changes only along lattice adjacency.** DC→PO must pass EC. This is what makes "motion = topological change" representable.

**5-2. Force is a vector field.** The Talmy force resolution (§4-B) decides, per pair, **which adjacent state** it drives toward and **how strongly**. `result=motion` → drives one transition; `result=rest` → holds. Force = engine, lattice = rail.

**5-3. Motion is a trajectory.** A (multi-step) path from current to target state. E.g. escape = `NTPP→TPP→PO→EC→DC`; depletion = `FULL→…→EMPTY`. The **bottleneck** = which competing transition completes first.

**5-4. The signature is trajectory-bearing.** Structural signature = ⟨ topological-state graph + force vector field + target transitions + bottleneck ⟩, all gloss-stripped.

*日本語：位相＝状態、力＝ベクトル場、運動＝格子上の軌道。RCC-8 隣接は上記標準版に固定（§12解決）。スカラーは順序5段を既定（§12解決）。律速＝競合遷移のどれが先に完了するか。*

## 6. NODES / ノード

**6-1. Existence types (Jackendoff):** `Thing` / `Place` / `Event` / `State` / `Property` / `Time` / `Amount`.
**6-2. Roles:** attention `figure` (exactly one, MUST) / `ground`; force `agonist` / `antagonist`; path `source` / `goal`.
**6-3. Attributes (on the node):** `plexity`: individual / collection / mass; `boundedness`: bounded / unbounded; `drive`: self / other; optional `property` / `amount`.

Node shape: `{ id, type, roles:[...], tendency?, strength?, plexity?, boundedness?, drive?, state?:{pair,lattice,value}, gloss:"<not used in matching>" }`.

## 7. FRAME / フレーム
```
frame: {
  perspective: { locus: internal|external, motion: static|moving },
  attention:   { figure: <id>, window: <focused part> },
  tense:       { now-anchored: true, span: point|durative }
}
```

## 8. Graph encoding (JSON) / 符号化フォーマット
```json
{
  "nodes": [
    { "id": "n1", "type": "Thing", "roles": ["figure","agonist"], "tendency": "toward-motion", "strength": "weaker", "drive": "self", "gloss": "..." },
    { "id": "C",  "type": "Place", "roles": ["ground"], "gloss": "..." }
  ],
  "edges": [
    { "type": "CONTAIN", "container": "C", "contained": "resource" },
    { "type": "PATH", "from": "n1", "goal": "G", "dir": "to" },
    { "type": "BLOCK", "actor": "ant", "target": "n1", "intensity": 0.7 }
  ],
  "states": [
    { "pair": ["resource","C"], "lattice": "scalar", "value": "FULL", "target": "EMPTY" },
    { "pair": ["n1","G"], "lattice": "rcc8", "value": "DC", "target": "TPP" }
  ],
  "trajectory": {
    "drivers": [ { "by": "force-resolution", "moves": ["resource:FULL→EMPTY", "n1:DC→…→TPP"] } ],
    "binding": "resource reaches EMPTY before n1 reaches G → result=rest"
  },
  "frame": { "perspective": {"locus":"external","motion":"static"}, "attention": {"figure":"n1"} }
}
```

## 9. Composition grammar + standard macro dictionary / 合成文法＋macro辞書

Composition is **graph composition over shared nodes** (not a scalar product). Complex notions are macros expanded into primitives.

`INTO` = PATH(goal=X) + CONTAIN(X) · `ONTO` = PATH(goal=X) + SUPPORT(X) · `THROUGH` = PATH + CONTAIN(transit) · `OVER` = PATH + VERTICAL(upper=figure) + ¬CONTACT · `ESCAPE` = CONTAIN + RELEASE + NTPP→…→DC · `COUNTERFORCE` = COMPEL(a→b)+RESIST(b) · `ATTRACTION` = COMPEL(target→actor, dir=toward, ¬CONTACT) · `DIVERSION` = BLOCK(part)+PATH redirect · `REMOVAL` = RELEASE · `ENABLEMENT` = HELP ∨ RELEASE · `CAUSE` = force-resolution(result=motion) · `BALANCE` = force-resolution(result=rest, opposed) · `GO` = PATH+onset(motion) · `BE` = State(static) · `STAY` = RESIST+static · `MERGING` = DC→…→EQ · `SPLITTING` = its inverse · `SUPERIMPOSITION` = PO/EQ co-location (no force).

**Well-formedness:** force edges require actor/target; PATH requires source or goal; transitions follow §5-1 adjacency (no skips).

## 10. Matching / マッチング
1. **Normalize:** delete all gloss → relabel by role/type/structural position → canonical graph.
2. **Structural match:** graph isomorphism / edit distance over nodes(type,role) + topology + force edges.
3. **Trajectory match:** same-direction transition path on the lattice (a static isomorph with reversed trajectory is *not* a match).
4. **Systematicity weight (Gentner):** trajectory, force, and causal edges score higher than static config. Only pairs whose **force flow maps** count as "similar."
5. **Distance dial:** vary near↔far by gloss-vocabulary distance for display only.

## 11. Transfer-validity gate / 転用妥当ゲート
Before emitting any twin or move: "Do the **causal edges and trajectory** of the shared skeleton act in the **same direction** in the target situation?" Yes = transferable; No = reject. Logical connectives for this inference use NSM logical primes (`BECAUSE` / `IF` / `CAN` / `NOT` / `MAYBE`); these are not part of the signature.

## 12. Bottleneck typology (律速8型) / 律速8型 — bridge to Layer 2
1 drive-deficit · 2 path-blockade · 3 resource-depletion-leading · 4 stalemate/equilibrium · 5 leak/discharge · 6 binding (LINK) · 7 iterative-loop lock-in · 8 cascade-worsening (overshoot). The diagnosis output names a type; Layer 2 keys off it.

---

# Layer 2 — Strategy

## 13. Purpose & premise gate (Drucker) / 目的・前提ゲート
Always passed before treatment. **Purpose:** what is to be achieved — the same shape demands opposite moves by purpose (resource-depletion → prolong = concentrate / withdraw = empty early). **Premise check:** does the diagnosis (environment, capability, mission) match reality? If misaligned, reject before treating — a wrong diagnosis makes strategy and delivery worthless.

## 14. Strategy mapping (type → principle → direction) / 戦略マップ

| Type | Classical principle | Move direction |
|---|---|---|
| 1 drive-deficit | Sun Tzu: avoid strength, strike emptiness; win without fighting | avoid head-on; reach goal via a weak contact / unexpected path |
| 2 path-blockade | Liddell Hart: indirect approach | bypass on the line of least expectation; pin into a dilemma |
| 3 resource-depletion | Clausewitz center of gravity + Sun Tzu speed | stop dispersing; concentrate the remainder on one decisive point; secure refill |
| 4 stalemate | Sun Tzu: meet with the orthodox, win with the unorthodox | break symmetry with an asymmetric third move; shift the fulcrum |
| 5 leak/discharge | Clausewitz "all force one direction" + OODA | seal the leak; concentrate force on the main path |
| 6 binding (LINK) | Sun Tzu: win without fighting | don't pull against it; cut/loosen the LINK or move the anchor |
| 7 loop lock-in | Boyd OODA | enter the loop, change tempo to break it; shift orientation at a branch |
| 8 overshoot | Clausewitz culminating point | find the culminating point, stop just before; damp the momentum |

Cross-cutting meta: **"should we fight at all"** (Sun Tzu) — changing the arena is always an option ranked above the moves.

## 15. Classical principle catalog / 古典原理カタログ
Sun Tzu (win-then-fight / avoid-strength / win-without-fighting); Clausewitz (Schwerpunkt / culminating point / friction & fog); Liddell Hart (line of least expectation / dislocation→exploitation / horns of a dilemma); Boyd OODA (tempo, get inside the loop, sharpen with experience); Drucker (theory of the business / customer creation / planned abandonment); Aristotle Rhetoric; Minto Pyramid; Cialdini Influence. Sieve candidates for extension: Lanchester, Thirty-Six Stratagems, Musashi *Book of Five Rings*, Machiavelli.

---

# Layer 3 — Transmission

## 16. Audience-adaptive arrangement, content-invariant / 伝達
**Iron rule:** only tone, proportion, structure, and analogy are tailored to the audience. **Diagnosis precision and treatment quality never change.** Bending substance to persuade is forbidden.
- **Attribute → arrangement:** ethos/pathos/logos/kairos proportion (Aristotle); conclusion-first, SCQA, MECE (Minto); reciprocity / authority / social proof / scarcity for reach (Cialdini — for delivering the true thing only).
- **Default = plain + transparent (show the thinking, in everyday language):** deliver the full reasoning, but lead with one everyday metaphor or picture for the structure and render every finding in plain words a smart layperson grasps on first read. **No machinery names by default** — no primitive codes, no role labels (figure/agonist), no bottleneck-type numbers, no terms like "systematicity" or "RCC". Twins as plain stories; the move in concrete terms with the felt reason "why it works". The plain trace IS the deliverable — if it does not land, no one adopts the method.
- **Opt-in "show the machinery":** on request, expose the force graph, primitive/role labels, the bottleneck type, the applied classical principle, and the diagnosis→guideline→action kernel.
- **Compact mode (on request):** collapse to the move + felt reason only when the user asks for just the answer / TL;DR.
- **Twins (evidence):** present in the reader's language (no source-language text; keep source name + URL as a reality anchor). Attach one `story` per twin: "in [a distant field], someone hit your exact shape; the common trap is [X]; they escaped via [solution]." Role = pathos + social proof. Return = jp_title / jp_same / jp_steal / story.

---

## 17. Processing pipeline (engine) / 処理フロー
0. **Recon (L0):** push the input down the depth ladder (§R1). T1 = elicit decisive facts from the user; T2 = the AI gathers and cites web evidence (passive listening, traces, switched-from); T3 = consented field observation / ingested consented sensor streams. Mark unsourced elements `provisional`; never fabricate (§R4).
1. **Extract (L1):** situation → force-skeleton graph + bottleneck type + signature.
2. **Gate:** confirm/infer purpose + premise check.
3. **Strategy (L2):** type → classical principle → actively generate moves (branch on purpose).
4. **Ground:** web-grounded real twins + sources reinforce the move. **Twins are mandatory output even for pure-diagnosis requests; omit only on explicit user request.**
5. **Transmit (L3):** arrange by audience; default plain everyday-language transparent (metaphor-first, no machinery names), machinery on opt-in, compact on request.
6. **Accumulate:** bind type/move/(outcome) to a mark; treatment for the same shape refines with experience (emergent).

## 18. Worked cross-domain example / 実例
**A Business:** company (figure/agonist, toward-motion, weaker, drive=self); funds = container C `FULL→EMPTY`; PATH(dir=to) toward bankruptcy G; investor (antagonist) BLOCK / RELEASE / HELP.
**B Diving:** diver (figure/agonist); air = container C `FULL→EMPTY`; PATH toward surface G; buddy (antagonist) HELP / RELEASE.
**Shared signature:** `figure(Thing,agonist,toward-motion,weaker)`, `C(Place,ground)`, `antagonist(Thing)`; `CONTAIN(C⊃resource)`, `PATH(figure→G,dir=to)`, `BLOCK|RELEASE|HELP(antagonist→figure)`; states `(resource,C)=scalar FULL→EMPTY`, `(figure,G)=rcc8 DC→…→TPP`; trajectory: two competing transitions, **binding = C:EMPTY arrives before figure:G → result=rest (death / bankruptcy)**. Transfer: ① consumption-rate vs path-length; ② secure refill/helper before the boundary; ③ bottleneck = "time-to-EMPTY − time-to-exit". Coral white-band disease and Napoleon's retreat share the same signature.

---

## 19. Conformance / 準拠条件 (benchmark-testable core)
An implementation is **FSS-conformant** iff:
- **C1.** Extraction outputs a graph using **only** the §4 primitives (or §9 macros expanding to them); unknown relations MUST map to primitives or be rejected.
- **C2.** Exactly **one** `figure` is assigned (MUST).
- **C3.** All surface content is in `gloss` and is **never** consulted during matching (MUST).
- **C4.** Topology is represented as states on a §5 lattice; forces as §4-B edges; a `trajectory` with an explicit `binding` constraint is produced (MUST).
- **C5.** Every state transition follows lattice adjacency; no skips (MUST).
- **C6.** Matching ignores gloss and weights trajectory/force/causal edges above static configuration (systematicity) (MUST).
- **C7.** No twin or move is emitted unless it passes the §11 transfer-validity gate (MUST).
- **C8.** Layer-2 output passes the §13 purpose/premise gate (MUST) and SHOULD map bottleneck type → principle per §14.
- **C9.** Layer-3 adaptation MUST NOT alter diagnosis/strategy content. The reasoning is **shown by default in plain everyday language** (metaphor-first, no machinery names); the technical machinery (graph, primitives, type) is shown on opt-in; output MAY be collapsed to answer-only on request.
- **C10.** Every node/edge/state traces to **gathered-cited** or **user-elicited** evidence; unsourced elements are elicited, marked `provisional`, or omitted — **never invented**. A diagnosis resting only on SAY-level input MUST be flagged low-fidelity (MUST; §R1, §R4).
- **C11.** Any field or sensor data is **consent-bound**; the implementation MUST NOT perform or design non-consensual sensing or recording (MUST; §R3).

*日本語：C1–C11 が「FSS 準拠」の定義。④ベンチマークはこの集合（特に C3 ドメイン盲・C6 systematicity・C7 転用ゲート・C10 捏造禁止）を採点対象にする。C11 は同意の一線。*

## 20. Preset interface & extension hooks / preset インタフェース
The body above is **preset-free and self-standing**. An ontology *preset* MAY extend three slots without changing the body:
- **NODES atom vocabulary** — a closed pictographic atom set typing participants (nodes = things).
- **Axis / frame vocabulary** — additional `frame` axes or display coordinates.
- **Corpus** — a signature-indexed case library replacing/augmenting LLM-memory retrieval (mitigates fabrication risk).
The reference preset (Phoenician atom layer, 21-axis coordinate, operation system, "cosmic map") ships **separately** as a flagship demonstration, not part of the standard.

## 21. Versioning & open items / 版管理・未決
**Resolved at v1.0:** RCC-8 neighborhood fixed to the canonical conceptual-neighborhood graph (§5-1); scalar fixed to ordered bands (default 5) with optional continuous `intensity`; name fixed to *FSS — Force-Structure Signature*.
**v1.0 revision (2026-05-29):** added **Layer 0 — Reconnaissance** (§R1–R4): depth ladder (SAY→DO→FEEL→WHY→latent strain), hypothesis-directed recon, acquisition tiers (T1 elicit / T2 AI-web / T3 consented field & sensor incl. the "absorbing brain" consented-sensor ingestion model), no-fabrication rule; pipeline step 0; conformance C10–C11. Step 3 twins made mandatory output (consistency fix from first test-invoke: twins were dropping on pure-diagnosis prompts).
**Remaining before v1.0 stable:** (a) ✓ engine validated end-to-end (2026-05-29 test-invoke, 5/5 conformance); (b) an optional ontology preset (separate; not required to run the method); (c) corpus-mode reference index (optional).

## 22. Sources / 出典
Talmy *Toward a Cognitive Semantics* (force dynamics, schematic systems); Lakoff & Johnson (image schemas); Randell-Cui-Cohn RCC-8 + conceptual neighborhood; Allen interval algebra; Wierzbicka/Goddard NSM (65 primes); Jackendoff *Conceptual Semantics*; Gentner Structure-Mapping / MAC-FAC. Strategy/rhetoric: Sun Tzu, Clausewitz, Liddell Hart, Boyd, Drucker, Aristotle, Minto, Cialdini. Recon (Layer 0): Mitani Koji (現場主義 / ハカる力 / 重要思考); Webb et al. *Unobtrusive Measures* (non-reactive: traces / archival / covert); digital ethnography & netnography; thick data ⊕ big data (ground truth + hidden dimensions); Christensen JTBD (the milkshake; hired / fired / switched-from); passive listening & pain-mining (reviews / social / support); affective & ambient computing (consented biometric streams). Validity context: TRIZ (contradiction → principle dictionary), analogical prompting (Yasunaga 2023), Puranam 2025 (LLM-alone structural-match weakness → force-skeleton + grounding + human veto compensate).

---

*v1.0 (stable). Generated copy of canonical 52-kendama/FSS-spec-v1.0.md. Engine validated 2026-05-29 (test-invoke, 5/5 conformance).*
