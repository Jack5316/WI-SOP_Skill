# WI-SOP Skill · 作业指导书评审技能（洪工标准）

A reusable Claude **skill** for writing and reviewing manufacturing **Work Instructions (WI / 作业指导书 / SOP)** to a senior engineer's ("洪工") standard.

It was distilled from two real artifacts — 洪工's original draft of a *Horizontal Water Tank Assembly Work Instruction* (《卧式水箱装配作业指导书》) and his first round of review comments — and then **abstracted** so it applies to any future WI, not just the water tank.

---

## What it does

The core test behind every check is one question:

> **能不能让一个没做过这道工序的工人，照着指导书独立、安全、无歧义地把活干对？**
> *Can a worker who has never done this operation follow the instruction and get it right — independently, safely, and unambiguously?*

The skill combines two mechanisms:

1. **A binary QA checklist (determinism).** 31 PASS/FAIL items covering every point 洪工 flagged. Run it and you reproduce his review — no item slips through, regardless of who reviews.
2. **A writer ↔ editor iteration loop (process).** Agent 1 (writer) drafts/revises; Agent 2 (editor) reviews against the principles and checklist, anchoring specific, actionable comments to each step — exactly how 洪工 wrote his 批注. Iterate **≥ 3 rounds until the checklist is all-PASS.**

The checklist drives the iteration; all-PASS is the convergence signal.

---

## Repository layout

```
work-instruction-review/
├── SKILL.md                         # Entry point: workflow + when to trigger
└── references/
    ├── hong-principles.md           # 5 universal review dimensions + 13 principles + 洪工's question bank
    ├── qa-checklist.md              # Binary PASS/FAIL gate (A–G, 31 items) + product-specific area
    ├── extending-to-new-WI.md       # How to adapt the skill to a different product/process
    └── coverage-check.md            # Proof the checklist reproduces 洪工's real review marks
```

---

## The three-layer design (so it generalizes)

| Layer | Content | When you write a new WI |
|---|---|---|
| **Universal dimensions** | 5 lenses: Reproducible · Verifiable · Complete · Safe · Usable | **Unchanged** — always apply |
| **General principles & checklist** | 13 principles, checklist A–G | **Mostly kept**; trim what doesn't apply |
| **Concrete examples** | torque values, wrap turns, flange order, tank-specific part names | **Must be replaced** with the new process's real data |

> The principles and question bank are **prompt cards, not a closed list**. New products (electrical, pressure test, chemicals, welding…) surface new risks — add them in the same format. See `references/extending-to-new-WI.md`.

---

## The 5 universal review dimensions

1. **Reproducible (可复现)** — tool + method + parameters + assembly order + starting point all present, so any worker gets the same result.
2. **Verifiable (可核对)** — exact names, specs/quantities, numeric torque, and an end-state criterion ("done when…") a third party can check.
3. **Complete (完整)** — no skipped steps; includes move/disassembly/finishing; real photos at key angles.
4. **Safe (安全)** — purpose, operation order, command rules, state confirmation, hazard zones for high-risk steps. **Safety items are a hard veto.**
5. **Usable (可用 / layout)** — landscape, image-column / text-column split, one step per page, a "verify/probe" column per step.

---

## How to use

1. Install the skill (drop the `work-instruction-review/` folder into your skills directory, or install the packaged `.skill` file).
2. Ask Claude to write or review a work instruction — e.g. *"按洪工标准评审这份装配作业指导书"* or *"帮我补全这份 WI 的步骤并出自检清单"*.
3. Claude runs the writer ↔ editor loop, gated by the QA checklist, and delivers a final draft plus a review log showing each round's FAIL → fixed.

---

## Provenance

Built from 洪工's review of 《卧式水箱装配作业指导书》: 12 formal cell comments (批注) in the review version + 18 inline per-step probing questions in the original draft's "verify" column, plus layout requirements. `references/coverage-check.md` maps each of these back to a specific checklist item.
