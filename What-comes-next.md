# 🗺️ What comes next

This is the working plan as of **25 November 2026**. It is not a new design paper.

The original build plan is [docs/04](https://github.com/guzino/absence-critic/blob/main/docs/04-implementation-roadmap.md). The engineering notes are in [plans/](https://github.com/guzino/absence-critic/tree/main/plans).

<p align="center">
  <img alt="A path of four stones. The first holds a glowing clipboard. Then a small robot behind a gate, a locked folder, and a faint magnifying glass." src="https://raw.githubusercontent.com/wiki/guzino/absence-critic/images/roadmap.jpg" width="880">
</p>

| 1️⃣ Now | 2️⃣ Only if it earns it | 3️⃣ Where the model is blind | 4️⃣ Only if words fail |
| --- | --- | --- | --- |
| ⭐ A fair scorecard | 🤖 A smaller helper, still behind the gate | 🔒 Your team's own notes | 🔍 Smarter search |

The picture is the shield's remaining path. The next experiment sits beside it: **generative design**, in the section below. Same principle. A new kind of question. Not a result yet.

> [!NOTE]
> The shield already runs. Version **0.1.5** is on PyPI. A **benchmark scorecard with an independent judge** is published on the wiki. All **38** public benchmark items now have an independent human label ([#126](https://github.com/guzino/absence-critic/pull/126), which closed [#40](https://github.com/guzino/absence-critic/issues/40)).

---

## 1️⃣ A fair scorecard

Do this before swapping models or adding a fancier search.

Today a pass/fail check is too easy. If an answer merely mentions missing data, it passes. A one-line sticky note passes that check on the tricky questions, so it looks as good as the full helper.

A graded scorecard already exists. Under an independent judge on Grok, sticky note **0.72 / 0.64** and full shield **0.88 / 0.83** (standard / hard biased). A second answering model is on [Measured results](Measured-results). All 38 public benchmark items are labeled by **ovitrif** ([#126](https://github.com/guzino/absence-critic/pull/126)).

Still open:

- **Saved gold critiques.** The train and held-out sets (15 and 4) are still mostly the authors'. A larger independent gold set is separate from the public benchmark labels.
- **Hard questions, more than one chatbot.** Done for Grok, **`gpt-4o-mini`**, and open-weight **`llama-3.3-70b`** with a **Grok** judge ([Measured results](Measured-results), [issue 109](https://github.com/guzino/absence-critic/issues/109)).
- **Say the sample size.** A clue from one model is fine if it is labeled as a clue.

The saved rehearsal (the fixture run that scores 15 out of 15) stays a "the program still runs" check. Do not cite it as the result.

[Issue 78](https://github.com/guzino/absence-critic/issues/78) asked for the graded scorecard and harder questions. Those pieces landed. The issue stays open until a live hard-question run shows the arms do not all sit on the ceiling.

## 2️⃣ A smaller helper, only if it earns the job

The helper today is a careful prompt. A recipe exists to train a smaller, faster helper later. That smaller helper is **not** the default.

It becomes the default only when all of these are true:

1. On report cards it was **not** trained on, the worry band and the next step match, and it does not invent notebook ids.
2. The rehearsal still passes with it wired in as an optional helper, not as the default.
3. A person spot-checks one live run: tricky questions and plain questions.
4. Plain questions still do not grow a survivorship warning.

Until then, the prompt stays the helper people get.

## 3️⃣ Notebooks where the chatbot is blind

On famous public stories, a strong model already knows the classic warning. The notebook changed little there.

On notes the model had never seen, the notebook was the whole difference: **8 of 8** with it, **0 of 8** without it, on made-up internal records.

The useful next use is a team pointing the notebook at its own post-mortems and running the check in [eval/org_store](https://github.com/guzino/absence-critic/blob/main/eval/org_store/README.md).

Private notes stay in a separate folder. They are not committed. There is no login website in this plan.

New notes from a person wait until a human accepts them. A note with no source does not get in.

## 4️⃣ Smarter lookup, only if word matching fails

Lookup matches words. That is a limit, and it is on purpose. A vector search that pulls in more "winner" text would look advanced and still miss the empty spots.

If a team's notebook gets too big for word matching, the next step is a new notebook plug with the same rule: **only the helper reads it.** The loop does not change for that.

---

## 5️⃣ Generative design

The shield looks at answers. This experiment asks the same question about things a model is asked to invent.

Ask for an e-bike, a settings screen, or a chair. The model usually copies the designs that were published: the battery in the frame, the tab bar at the bottom, the four-leg plan. Those are the planes that came home.

"Be creative" is a sticky note. It can surprise you. It does not remember designs that were tried and dropped, or why they died, so it cannot notice when an old reason no longer applies.

The writer still never reads the notebook. The helper names the usual filter, looks up failed or abandoned work, and only then asks for a few designs in the gaps. A second check asks whether each design can be built, whether it serves the brief, and whether it invented a dead product. A plain spec, a tight constraint, or a how-to stays a normal design.

Two places only, for the first try: physical products, and software screens. Not medicines.

Nothing here is measured. We do not know yet if designs aimed at the gaps beat "be creative" on usefulness. The spec is [Generative AbsenceCritic](https://github.com/guzino/absence-critic/blob/plans/generative-design/docs/05-generative-absencecritic.md). The build order is [plans/generative.md](https://github.com/guzino/absence-critic/blob/plans/generative-design/plans/generative.md):

1. New fields and report cards that do not change today's shield.
2. The design loop on saved rehearsals, including a brief that stays ordinary.
3. A few public notes about real abandoned designs, each with a source. No invented products. A team's own killed projects stay private.
4. Freeze the briefs and the success rules before any live answers.
5. A live comparison only when someone asks: the ordinary answer, "be creative", the helper without the notebook, and the full loop.

It counts as a success only if the new designs are not full of fake history, are about as buildable as the ordinary answer, are newer than that answer, and are at least as useful as "be creative." If not, we say so. A sketch is not permission to build a lapsed patent.

---

## 🚫 What we will not do to look finished

- One prompt that both writes and critiques.
- Letting the writer read the notebook.
- Inventing a failure that is not in the notes.
- Inventing a dead product so a new design looks researched.
- Treating a design sketch as legal clearance to build something.
- Scraping the live web inside tests and calling that "all the failures."
- Training the writer on the notebook so it "sounds careful."
- Turning on a new default model because a training loss went down.
- Rewriting the original papers in `docs/` as a side effect of this work.

---

## ✅ Already built

| Step | Plain meaning | Status |
| --- | --- | --- |
| Phase 0 | The four-step loop runs | 🟢 Shipped |
| Phase 1 | Notes can be added, held back, and kept private | 🟢 Shipped, without a web crawler and without a login server |
| Phase 2 | Saved report cards, a split so training cannot grade itself, a place to plug in a local helper | 🟢 Shipped. The default is still the prompt |
| Phase 3 | Grade an existing answer, export practice pairs, a benchmark skeleton, a team-notebook check | 🟢 Shipped as tools. Not a published proof |

The generator never reads the failure notebook. That sentence does not expire.
