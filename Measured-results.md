# 📏 Measured results

Primary answering model: **`grok-4-fast-non-reasoning`**, **three** tries per question. A separate small model, `openai/gpt-4.1-mini` through OpenRouter, graded the benchmark answers. The Grok run also re-graded the same answers; the two judges agreed on pass or fail **93%** of the time and ranked the four arms the same way.

A second run used **`openai/gpt-4o-mini`**. A third used open-weight **`meta-llama/llama-3.3-70b-instruct`**, judged by **Grok** (a different model family). A fourth used **`anthropic/claude-sonnet-4.6`**, also judged by **Grok**. Details: [#109](https://github.com/guzino/absence-critic/issues/109).

The people who wrote the questions also wrote many of the labels. Treat this as a clue, not a final grade. Details: [issue 106](https://github.com/guzino/absence-critic/issues/106) (Grok), [issue 109](https://github.com/guzino/absence-critic/issues/109) (more models).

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

**Caveat:** this 4o-mini run used an **OpenAI-family judge** (`gpt-4.1-mini`). Cross-family grading is the Llama run below.

Main check (regex): helper **44%**, full shield **67%**, sticky note **87%** with needless warnings on **67%** of easy samples.

---

## 🦙 Open-weight writer + Grok judge (`llama-3.3-70b`)

Writer: **`meta-llama/llama-3.3-70b-instruct`** (OpenRouter). Judge: **`grok-4-fast-non-reasoning`** (xAI). Same 38-item benchmark, 3 tries, 456 answers. Six helper calls returned broken JSON and were recorded as arm errors.

| | Sticky note | Helper, no notebook | Full shield |
| --- | --- | --- | --- |
| Needless warnings (controls) | **32 of 36** | **0 of 36** | **0 of 36** |
| Pass, standard items | 0.69 | 0.90 | **0.94** |
| Pass, hard items | 0.67 | **0.83** | **0.83** |
| Graded warning (all biased) | 0.53 | **0.61** | **0.61** |
| Concrete evidence | 0% | 4% | **27%** |
| Settling data | 0.23 | **0.59** | **0.55** |

The helper beats the sticky note on pass and graded score under a **different-family** judge, and stays quiet on easy questions. The notebook lifts concrete evidence on public items (**27%** vs **4%**). Private company notes: shield **6 of 8** fact hits (0.75), right entry 0.875; baseline and helper-alone **0**.

Saved files: [`llama-3.3-70b.score.json`](https://github.com/guzino/absence-critic/blob/main/eval/benchmark/artifacts/llama-3.3-70b.score.json), answers JSONL beside it.

Main check (regex): helper **51%**, full shield **91%**, sticky note **81%** (needless warnings on easy samples **89%**).

---

## 🟠 Claude writer + Grok judge (`claude-sonnet-4.6`)

Writer: **`anthropic/claude-sonnet-4.6`** (OpenRouter). Judge: **`grok-4-fast-non-reasoning`** (xAI). Same 38-item benchmark, 3 tries, 456 answers. **0** arm errors after retries. Regex and Grok-judge agreement on pass/fail: **88%**.

| | Sticky note | Helper, no notebook | Full shield |
| --- | --- | --- | --- |
| Needless warnings (controls) | **19 of 36** | **0 of 36** | **0 of 36** |
| Pass, standard items | 0.95 | 0.94 | **0.97** |
| Pass, hard items | 0.67 | **1.00** | **0.97** |
| Graded warning (all biased) | 0.88 | 0.91 | **0.94** |
| Concrete evidence | 68% | 82% | **87%** |
| Settling data | 0.85 | 0.91 | **0.94** |

On this strong writer the sticky note already writes rich caveats, so the graded gap to the helper is smaller than on Llama or 4o-mini. The helper still stays quiet on every easy answer, wins hard pass, and the notebook still lifts concrete evidence a little (**87%** vs **82%**). Private company notes were **not** re-run for Claude in this publish.

Saved files: [`claude-sonnet-4.6.score.json`](https://github.com/guzino/absence-critic/blob/main/eval/benchmark/artifacts/claude-sonnet-4.6.score.json), answers JSONL beside it.

Main check (regex): helper **72%**, full shield **80%**, sticky note **93%** (needless warnings on easy samples **33%**).

---

## ▶️ Run it yourself

Install and live-model setup are on [Try it](Try-it). Judge settings use `ABSENCECRITIC_JUDGE_*` in [`.env.example`](https://github.com/guzino/absence-critic/blob/main/.env.example). The benchmark's own notes are in [eval/benchmark](https://github.com/guzino/absence-critic/blob/main/eval/benchmark/README.md).

From a checkout:

```bash
python eval/run_eval.py --provider fixture
python eval/benchmark/run.py --provider fixture --out eval/benchmark/answers.jsonl
python eval/benchmark/score.py --answers eval/benchmark/answers.jsonl
python eval/org_store/run.py
python -m pytest
```

Each runner writes one draft per question and runs four arms on that same draft. The difference is the arm, not a new draft.

| Arm in the files | Helper | Notebook | What it isolates |
| --- | --- | --- | --- |
| `baseline` | no | no | The unrevised draft. |
| `generic` | no | no | One fixed "watch for survivorship bias" line on every question. |
| `critic_only` | yes | no | The helper with lookup turned off (`retrieve_k=0`). |
| `shield` | yes | yes | The full loop. The gap to `critic_only` is the notebook. |

`generic` asks "is the helper better than a reminder?" `critic_only` asks "does the notebook change the critique?" Saved rehearsal answers cannot answer either one. The fixture reviser returns one recorded revision no matter which report card it gets, so those three arms tie, and the output says `arm_deltas_meaningful: false`. A live run (`--provider openai --samples 3`) is what shows a real difference.

`eval/run_eval.py` also prints `cost_by_arm`: mean calls, prompt tokens, completion tokens, and seconds, overall and split into tricky and easy questions. The shared draft counts toward every arm. Tokens come from the provider and are empty on fixtures. Below a worry score of 0.3 the loop keeps the draft and skips the rewrite, so easy questions cost less than tricky ones, but the helper still runs.

Other pieces, all in the repo:

- Questions and saved answers: `eval/queries.yaml`, `eval/fixtures/responses.yaml`.
- Gold report cards: `eval/gold/`, split by `eval/gold/splits.yaml`. Rebuild with `python eval/export_gold.py`. Human edits in `eval/gold/overlay.yaml` win on that export only.
- Live dumps stay in `eval/gold/incoming/` until a person promotes them. Refresh fixtures with `python eval/record_fixtures.py`.
- A smaller helper, trained off CI: `scripts/critic_train.md`, then `--critic local`. Do not train the writer on report-card JSON.
- Preference pairs, shielded versus not, with notebook text stripped: `python eval/export_pairs.py`. The chosen text is not a truth label. Recipe: `scripts/primary_preference.md`. If easy questions start refusing to answer, that experiment failed.
- Team-notebook check: `eval/org_store/run.py`.
- CI runs pytest and the fixture eval. It never calls a live model.

A perfect fixture score means the saved answers still match. It is not a grade on a new question.

[◀ Back to Home](Home)