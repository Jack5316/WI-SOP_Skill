# WI-SOP Skill · 作业指导书评审技能（洪工标准）

A reusable Claude **skill** for writing and reviewing manufacturing **Work Instructions (WI / 作业指导书 / SOP)** to senior engineers' standard (洪工 + 周工, two real review rounds).

It was distilled from real artifacts around a *Horizontal Water Tank Assembly Work Instruction* (《卧式水箱装配作业指导书》): **洪工's** first-round review of the original draft (steps / parameters / safety), then **周工's** second-round comprehensive review of the revised draft (photo detail, parameter *verifiability*, component purpose) — and then **abstracted** so it applies to any future WI, not just the water tank.

> The second round surfaced a genuine conflict between the two engineers — 洪工: "give a specific torque value"; 周工: "don't fix a torque you can't verify later (an electric drill can't read 20 N·m)." The skill resolves it into one rule: **a number is only valid if the on-site tool can achieve it *and* a later inspector can check it; otherwise drop to a verifiable end-state criterion.** (See principle 5.)

---

## What it does

The core test behind every check is one question:

> **能不能让一个没做过这道工序的工人，照着指导书独立、安全、无歧义地把活干对？**
> *Can a worker who has never done this operation follow the instruction and get it right — independently, safely, and unambiguously?*

The skill combines two mechanisms:

1. **A binary QA checklist (determinism).** 40 PASS/FAIL items covering every point both engineers flagged across the two rounds. Run it and you reproduce their review — no item slips through, regardless of who reviews.
2. **A writer ↔ editor iteration loop (process).** Agent 1 (writer) drafts/revises; Agent 2 (editor) reviews against the principles and checklist, anchoring specific, actionable comments to each step — exactly how the engineers wrote their 批注. The editor wears **two lenses**: 洪工's (missing steps, vague parameters, safety gaps) and 周工's (photo detail, verifiability, component purpose). Iterate **≥ 3 rounds until the checklist is all-PASS.**

The checklist drives the iteration; all-PASS is the convergence signal.

---

## Repository layout

```
work-instruction-review/
├── SKILL.md                         # Entry point: workflow + when to trigger
└── references/
    ├── hong-principles.md           # 5 universal review dimensions + 14 principles + question bank (洪工 + 周工)
    ├── qa-checklist.md              # Binary PASS/FAIL gate (A–G, 40 items) + product-specific area
    ├── extending-to-new-WI.md       # How to adapt the skill to a different product/process
    └── coverage-check.md            # Proof the checklist reproduces both engineers' real review marks
```

---

## The three-layer design (so it generalizes)

| Layer | Content | When you write a new WI |
|---|---|---|
| **Universal dimensions** | 5 lenses: Reproducible · Verifiable · Complete · Safe · Usable | **Unchanged** — always apply |
| **General principles & checklist** | 14 principles, checklist A–G | **Mostly kept**; trim what doesn't apply |
| **Concrete examples** | torque values, wrap turns, flange order, tank-specific part names | **Must be replaced** with the new process's real data |

> The principles and question bank are **prompt cards, not a closed list**. New products (electrical, pressure test, chemicals, welding…) surface new risks — add them in the same format. See `references/extending-to-new-WI.md`.

---

## The 5 universal review dimensions

1. **Reproducible (可复现)** — tool (incl. power-tool spec) + method + parameters + assembly order + starting point all present, so any worker gets the same result.
2. **Verifiable & checkable (可核对/可检验)** — exact names, specs/quantities, and an end-state criterion ("done when…") a third party can check. **A number is only valid if it can actually be measured on-site and verified afterward — an unmeasurable torque is fake precision (周工).**
3. **Complete (完整)** — no skipped steps; includes move/disassembly/finishing; real photos at key angles; **each installed part states what it's for (周工).**
4. **Safe (安全)** — purpose, operation order, command rules, state confirmation, hazard zones for high-risk steps. **Safety items are a hard veto.**
5. **Usable (可用 / layout + photos)** — landscape, image-column / text-column split, one step per page, a "verify/probe" column per step; **photos must be plentiful, in-focus, two-tier (overall locator + close-up detail), with tool-in-use action shots and arrows pointing to the exact spot/hole (周工).**

---

## How to use

1. Install the skill (drop the `work-instruction-review/` folder into your skills directory, or install the packaged `.skill` file).
2. Ask Claude to write or review a work instruction — e.g. *"按洪工标准评审这份装配作业指导书"* or *"帮我补全这份 WI 的步骤并出自检清单"*.
3. Claude runs the writer ↔ editor loop, gated by the QA checklist, and delivers a final draft plus a review log showing each round's FAIL → fixed.

---

## Provenance

Built from two real review rounds of 《卧式水箱装配作业指导书》:
- **洪工 (round 1):** 12 formal cell comments (批注) in the review version + 18 inline per-step probing questions in the original draft's "verify" column, plus layout requirements.
- **周工 (round 2):** 9 comprehensive comments on the revised draft — more/clearer photos, locate-the-spot close-ups, tool-in-use shots, power-tool spec, lifting-ring & hole-position callouts, component-function overview, and the "don't fix an unverifiable torque" rule.

`references/coverage-check.md` maps each of these (12 + 18 + 4 layout + 9 = all of them) back to a specific checklist item.
