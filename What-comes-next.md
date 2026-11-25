# What comes next

This page is the working plan as of 25 November 2026. It is not a new design paper. The original build plan is [docs/04](https://github.com/guzino/absence-critic/blob/main/docs/04-implementation-roadmap.md). The engineering notes are in [plans/](https://github.com/guzino/absence-critic/tree/main/plans).

The first build is in place: a writer, a helper, a small failure notebook, tests, and a way to grade an answer you already have. Version 0.1.3 is an early release. The tools exist. A fair public score does not, yet.

```mermaid
flowchart LR
  built["Built: the shield runs"] --> score["Next: a fair score"]
  score --> earn["Then: a smaller helper only if it earns it"]
  score --> notes["And: team notebooks, where the model is blind"]
```

## 1. A fair scorecard

This is the next job. Do it before swapping models or adding a fancier search.

Today a pass/fail check is too easy. If an answer merely mentions missing data, it passes. A one-line sticky note passes that check on the tricky questions, so it looks as good as the full helper. A graded scorecard already exists, and on one model it separated them (sticky note 0.58, helper 0.78). That was one chatbot and a small set.

Still open:

- **Someone else marks the answers.** The people who wrote the questions, the prompts, and the notebook also marked the test. Independent marks are 0 today. That is [issue 40](https://github.com/guzino/absence-critic/issues/40). A score graded by the authors is a rehearsal, not a proof.
- **Hard questions, more than one chatbot.** Some questions hide the trap in the wording (the cats that reached the vet, the helmet law). Run those live, on more than one model. Publish the graded scores, and publish how often a plain question gets a needless warning.
- **Say the sample size.** A clue from one model is fine if it is labeled as a clue.

The saved rehearsal (the fixture run that scores 15 out of 15) stays a "the program still runs" check. Do not cite it as the result.

[Issue 78](https://github.com/guzino/absence-critic/issues/78) asked for the graded scorecard and harder questions. Those pieces landed. The issue stays open until a live hard-question run shows the arms do not all sit on the ceiling, and until the labels are not only the authors'.

## 2. A smaller helper only if it earns the job

The helper today is a careful prompt. A recipe exists to train a smaller, faster helper later. That smaller helper is **not** the default.

It becomes the default only when all of these are true:

1. On report cards it was not trained on, the worry band and the next step match, and it does not invent notebook ids.
2. The rehearsal still passes with it wired in as an optional helper, not as the default.
3. A person spot-checks one live run: tricky questions and plain questions.
4. Plain questions still do not grow a survivorship warning.

Until then the prompt stays the helper people get.

## 3. Notebooks where the chatbot is blind

On famous public stories, a strong model already knows the classic warning. The notebook changed little there.

On notes the model had never seen, the notebook was the whole difference (8 of 8 with it, 0 of 8 without it, on made-up internal records).

The useful next use is a team pointing the notebook at its own post-mortems and running the check in [eval/org_store](https://github.com/guzino/absence-critic/blob/main/eval/org_store/README.md). Private notes stay in a separate folder. They are not committed. There is no login website in this plan.

New notes from a person wait until a human accepts them. A note with no source does not get in.

## 4. Smarter lookup only if word matching fails

Lookup matches words. That is a limit, and it is on purpose. A vector search that pulls in more "winner" text would look advanced and still miss the empty spots.

If a team's notebook gets too big for word matching, the next step is a new notebook plug with the same rule: only the helper reads it. The loop does not change for that.

## What we will not do to look finished

- One prompt that both writes and critiques.
- Letting the writer read the notebook.
- Inventing a failure that is not in the notes.
- Scraping the live web inside tests and calling that "all the failures."
- Training the writer on the notebook so it "sounds careful."
- Turning on a new default model because a training loss went down.
- Rewriting the original papers in `docs/` as a side effect of this work.

## Done already, so we do not rebuild it

| Step | Plain meaning | Status |
| --- | --- | --- |
| Phase 0 | The four-step loop runs | Shipped |
| Phase 1 | Notes can be added, held back, and kept private | Shipped, without a web crawler and without a login server |
| Phase 2 | Saved report cards, a split so training cannot grade itself, a place to plug in a local helper | Shipped. The default is still the prompt |
| Phase 3 | Grade an existing answer, export practice pairs, a benchmark skeleton, a team-notebook check | Shipped as tools. Not a published proof |

The armor from those plans still applies. The generator never reads the failure notebook. That sentence does not expire.
