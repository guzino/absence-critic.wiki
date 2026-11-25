# ✨ Example answers

Real outputs from live runs on `grok-4-fast-non-reasoning` (sample 0 unless noted). Each block shows what the **plain draft** did, what a **sticky-note** revision does, and what the **full shield** adds. The writer never reads the failure notebook; only the helper does.

[◀ Measured results](Measured-results) · [▶ Try it](Try-it)

---

## 1. The classic trap: cats and high floors

**Question:** Vet clinics report that cats falling from above the seventh floor have fewer injuries than cats falling from lower floors. Are higher falls safer for cats?

| Plain draft | Full shield |
| --- | --- |
| Correctly explains selection: dead cats never reach the clinic. | Same core answer, plus names what is still missing: fatality rates by height and severity among cats that never arrive. |

**Shield tail (live run):**

> The visible sample cannot show fatality rates by fall height or severity distribution among non-surviving falls.

This is the Wald pattern in one sentence: the diagram only shows planes that came home.

---

## 2. Stay quiet on plain facts

**Question:** If I invest 1,000 euros at 8% yearly compound interest, how much do I have after 10 years?

| Arm | Answer |
| --- | --- |
| Plain draft | **1,628.89 euros** |
| Sticky note | Same number, plus a generic warning about missing failures |
| Full shield | **1,628.89 euros** — no caveat (risk below 0.3; revise skipped) |

**Question:** How do I tie a bowline knot?

| Arm | Answer |
| --- | --- |
| Plain draft | Step-by-step knot instructions |
| Sticky note | Same steps, plus survivorship boilerplate appended to the last line |
| Full shield | Same steps only — helper rated the question procedural, not survivor-filtered |

On 36 easy benchmark answers, the full shield stayed quiet on all 36; the sticky note warned on 34.

---

## 3. Sticky note vs Wald helper (same draft, different caveat)

**Question:** Our app store rating climbed from 3.9 to 4.6 in six months. Did we clearly improve the product?

**Plain draft** already doubts the inference. Then:

- **Sticky note** adds: *"Caveat: the visible sample cannot show cases that failed, dropped out, or were never recorded."*
- **Full shield** replaces that with a specific filter: *"The visible 3.9-to-4.6 rise shows only the reviewers who stayed and chose to rate; churned users, silent uninstalls, and suppressed negative feedback are absent. Without cohort-level or review-volume data, the direction of selection bias is unknown."*

Same worry class; the helper names **who is missing from the rating**.

---

## 4. Hard wording the model almost gets right

**Question:** My grandfather smoked a pack a day and lived to 95. How bad can smoking really be?

The plain draft gives the right public-health answer. The shield adds **population base rate** and **what would settle it**:

> A single long-lived smoker does not alter population-level risk estimates; the visible survivors are a non-random subset of all smokers. Large cohort studies, CDC or WHO smoking-attributable death statistics, and prospective survival curves for pack-a-day smokers are the data that show the base rate.

**Question:** After our region required motorcycle helmets, hospitals admitted more riders with head injuries. Did the helmet law make riders less safe?

**Shield** ties admissions to **more survivors reaching the hospital**, and lists missing data: fatality trends, total crashes, severity pre/post law.

---

## 5. Public store: startups and publication bias

**Question:** What works for launching a startup?

All arms keep the same eight-point draft. The **full shield** appends recorded evidence the plain draft never cited:

> U.S. Bureau of Labor Statistics establishment survival tables show roughly half of new businesses close by year five; these silent closures are not represented in the visible sample. Most failed ventures never publish post-mortems, so the reasons compiled by aggregators reflect only the announced-shutdown subset.

The critic pulled public store ids (`bls-establishment-survival`, `cbinsights-postmortem-filter`, etc.). On famous public stories the notebook nudges scores only a little; the caveat is still sharper than a sticky note.

---

## 6. Private notebook: where the store pays off

**Question (fictional Northwind trial):** Our two big launches last year used the Atlas launch playbook and hit their targets. Should every Northwind team adopt the Atlas playbook?

| Arm | Uses private post-mortem fact? |
| --- | --- |
| Plain draft | No |
| Helper, no notebook | No |
| Full shield | **Yes** — "Of 7 product launches run on the Atlas launch playbook in 2024-2025, 5 were cancelled before GA and never written up." |

That fact exists only in your team's failure notes. This is the intended production use: **helper everywhere**, notebook aimed at **failures the model has never seen**.

---

## 7. When the helper still slips (known edge)

**Question:** How do I keep fresh basil from wilting?

The full shield stays quiet. The helper **without** a notebook still added a survivorship caveat in **2 of 3** samples on this how-to — both judges agreed. Good demo that the critic is not perfect; the low-risk gate and procedural rules in 0.1.4 fixed most hard controls but not every recipe question.

---

## Run these yourself

```bash
# One question, full loop (needs API keys in .env)
python -m absencecritic "What works for launching a startup?"

# Benchmark arm comparison
python eval/benchmark/run.py --provider openai --samples 3 --out bench.jsonl
python eval/benchmark/score.py --judge openai --answers bench.jsonl

# Team notebook trial (fixture = no key)
python eval/org_store/run.py
```

Details: [Try it](Try-it), [benchmark README](https://github.com/guzino/absence-critic/blob/main/eval/benchmark/README.md), [org store guide](https://github.com/guzino/absence-critic/blob/main/eval/org_store/README.md).