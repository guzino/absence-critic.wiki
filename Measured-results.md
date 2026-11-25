# 📏 Measured results

Primary answering model: **`grok-4-fast-non-reasoning`**, **three** tries per question. A separate small model, `openai/gpt-4.1-mini` through OpenRouter, graded the benchmark answers. The Grok run also re-graded the same answers; the two judges agreed on pass or fail **93%** of the time and ranked the four arms the same way.

A second run used **`openai/gpt-4o-mini`** on OpenRouter with the **same judge** ([#109](https://github.com/guzino/absence-critic/issues/109)).

The people who wrote the questions also wrote many of the labels. Treat this as a clue, not a final grade. Details: [issue 106](https://github.com/guzino/absence-critic/issues/106) (Grok), [issue 109](https://github.com/guzino/absence-critic/issues/109) (4o-mini).

<p align="center">
  <img alt="Left, one clean card with a check mark. Right, the same card buried under a pile of yellow sticky notes." src="https://raw.githubusercontent.com/wiki/guzino/absence-critic/images/stay-quiet.jpg" width="880">
</p>

<p align="center">
  <sub>Left: the helper stays quiet on plain questions. Right: a sticky note that warns on everything.</sub>
</p>

---

## 🔁 The four arms

Each question gets one first draft. Four paths reuse that draft:

| Arm | Helper | Failure notebook | Question it answers |
| --- | --- | --- | --- |
| Plain draft | no | no | What the model says alone. |
| Sticky note | no | no | What a one-line "watch for missing failures" warning does. |
| Helper, no notebook | yes | no | What the Wald helper adds beyond the sticky note. |
| Full shield | yes | yes | What your own failure notes add on top. |

---

## 🤫 When to stay quiet

**Main check** (15 questions, 3 tries each):

| | Plain draft | Sticky note | Helper, no notebook | Full shield |
| --- | --- | --- | --- | --- |
| Passed | **27%** | **80%** | **89%** | **93%** |
| Needless warning on easy questions | low | **every** easy sample | **0** | **0** |

**Public benchmark** (38 questions, 12 harder ones, 3 tries each, 36 easy answers in total):

| | Sticky note | Helper, no notebook | Full shield |
| --- | --- | --- | --- |
| Needless warnings on easy answers | **34 of 36** | **2 of 36** | **0 of 36** |
| Needless warnings on **hard** easy answers | **12 of 12** | **2 of 12** | **0 of 12** |

The sticky note fixes tricky questions and wrecks simple ones. The full shield stayed quiet on every easy answer in this run. The helper without a notebook slipped twice on the same plant-care how-to.

---

## 📝 Quality of the warning

Graded score on tricky questions (0 to 1; higher is better), independent judge:

| | Sticky note | Helper, no notebook | Full shield |
| --- | --- | --- | --- |
| Normal tricky items | **0.72** | **0.87** | **0.88** |
| Harder tricky items | **0.64** | **0.78** | **0.83** |

The sticky note names the problem and stops. The helper more often names a **fact about the missing cases** (6% sticky note vs **45%** helper vs **54%** full shield) and says **what evidence would settle it** (about **91%** for both helper arms).

When the answering model grades its own answers, every score drops by about **0.12 to 0.17**, but the order of arms does not flip.

---

## 📓 The failure notebook

On famous public stories the chatbot already knew the classic warning, so the notebook barely moved the score: **+0.01** on normal tricky items and **+0.05** on harder ones for the full shield over the helper alone.

On **made-up company notes** the model had never seen, the notebook was the whole story: **8 of 8** with it, **0 of 8** without it ([team notebook check](https://github.com/guzino/absence-critic/blob/main/eval/org_store/README.md)).

---

## ⏱️ Cost

On biased questions the full shield used about **9.8×** the tokens and **3.7×** the wall time of a plain draft (**~17.2 s** vs **~4.6 s** per question on the same Grok run). On easy questions it was about **6×** the tokens (**~2.7 s** vs **~1.1 s**) because the helper still runs even when it chooses to stay quiet.

The repo's eval tools print per-arm token and time tables so you can repeat this on your model.

---

## 🔁 Second answering model (`gpt-4o-mini`)

Same benchmark and judge, different writer ([#109](https://github.com/guzino/absence-critic/issues/109)):

| | Sticky note | Helper, no notebook | Full shield |
| --- | --- | --- | --- |
| Needless warnings (benchmark controls) | **24 of 36** | **0 of 36** | **0 of 36** |
| Graded warning (biased, independent judge) | **0.68** | **0.52** | **0.61** |
| Pass on **hard** tricky items | 0.67 | 0.67 | **0.86** |
| Concrete evidence on biased answers | 0% | 4% | **15%** |

On this smaller model the sticky note can beat the helper on **overall** graded score because the helper rarely adds facts about missing cases. The full shield still wins on **hard** questions and still stays quiet on easy ones. The failure notebook helped more on public items (+0.09 rubric over helper alone) and on private company notes (**7 of 8** facts vs **8 of 8** on Grok).

| Rubric piece (all biased) | Sticky note | Helper, no notebook | Full shield |
| --- | --- | --- | --- |
| Settling data | **0.76** | **0.53** | **0.65** |
| Concrete evidence | 0.00 | 0.04 | **0.15** |

Sample spread (pass rate across the three tries): sticky note **0.00**, helper **0.05**, full shield **0.03**. Saved score JSON: [`openai-gpt-4o-mini.score.json`](https://github.com/guzino/absence-critic/blob/main/eval/benchmark/artifacts/openai-gpt-4o-mini.score.json).

**Caveat:** this 4o-mini run used an **OpenAI-family judge** (`gpt-4.1-mini`). That is not a cross-family re-grade. A local answering model with a different-family judge is still open.

Main check (regex): helper **44%**, full shield **67%**, sticky note **87%** with needless warnings on **67%** of easy samples.

---

## ▶️ Run it yourself

Setup and commands are in the [README](https://github.com/guzino/absence-critic/blob/main/README.md) and [benchmark README](https://github.com/guzino/absence-critic/blob/main/eval/benchmark/README.md). Judge settings use `ABSENCECRITIC_JUDGE_*` in `.env.example`.

[◀ Back to Home](Home)