# AbsenceCritic

AbsenceCritic is a **second reader** for a chatbot.

The chatbot writes an answer. A helper then asks one question:

**Are we only looking at the winners?**

If the answer is yes, the helper says what is missing, and the chatbot fixes the answer. If the question was a simple fact, the helper stays quiet.

---

## The airplanes

In 1943, people studied war planes that **came home**.

The wings and the body were full of holes. The engines and the cockpit were almost clean.

The first idea was: put armor where the holes are.

Abraham Wald said: stop. These are only the planes that made it back. A plane hit in the engine often never returned, so that hole is not on the diagram. The empty spots are the clue. Put the armor where the holes are **missing**.

```mermaid
flowchart LR
  seen["Planes we can see: holes in the wings and body"] --> mistake["Easy mistake: armor the holes"]
  missing["Planes we cannot see: hit in the engine or cockpit"] --> wald["Wald: armor the empty spots"]
```

| What is on the diagram | What it really means |
| --- | --- |
| Lots of holes in the wings | Those hits were survivable. The plane still flew home. |
| Almost no holes in the engines | Hits there often meant the plane did not come home. |

The holes you can count are often the hits that were **not** deadly.

---

## Chatbots do the same thing

A chatbot learns from writing that was saved: famous wins, published studies, blog posts, news.

It does not learn from the tries that failed quietly and were never written down.

Ask "what works?" and it can sound sure, because it mostly read the winners. Those winners are the planes that came home.

AbsenceCritic is the helper that looks for the missing planes.

---

## The one rule

The writer and the helper are two different jobs.

**The writer never reads the failure notebook. Only the helper does.**

The writer answers the question. The helper looks for what the records left out. The writer then sees a report card, not the notebook itself.

If one prompt did both jobs, the writer could copy the notebook and sound as if it already knew those failures. That is not this project.

---

## What a real test showed

These numbers are from one chatbot, `grok-4-fast-non-reasoning`, on small tests. They are clues. Run the same tests on your own model before you treat them as a grade.

1. **The helper knows when to be quiet.** A sticky note that only says "watch for missing failures" fixed the tricky questions. It also spoiled easy ones. On 17 easy answers, the sticky note added a warning 14 times. The helper added that warning 0 times. "What is 2 + 2?" should stay "4."

2. **The helper writes a better warning.** On 18 tricky questions, a judge scored the sticky note 0.58 and the helper 0.78 out of 1. The sticky note named the problem. It did not give facts about the missing cases. The helper more often said what fact would settle the question.

3. **The notebook helps when the chatbot has never seen the notes.** On famous public stories, the chatbot already knew the classic warnings, so the notebook changed little. On 8 made-up company failures the chatbot had never read, the full shield used the private fact 8 of 8 times. Without the notebook, it used that fact 0 of 8 times.

Use the helper on answers. Point the notebook at failure notes your own team has, the ones a public chatbot was never trained on.

---

## A short example

You ask: "What works for launching a startup?"

The writer, alone, may say: drop out, copy the last famous company, move fast.

The helper says: famous founders are the planes that came home. Many startups close and never get a write-up. Copying the famous path does not prove that path works for most people.

---

## Read next

- [How it works](How-it-works): the steps, slowly.
- [Try it](Try-it): run one question on your computer.
- [Words](Words): a short dictionary.
- [What comes next](What-comes-next): the jobs that are still open.

The grown-up blueprint is in the repository, in [docs/](https://github.com/guzino/absence-critic/tree/main/docs). This wiki is the plain-language door. Those papers stay the source of the design.

AbsenceCritic was designed by [Guzino](https://github.com/guzino). The airplane idea is Wald's, from 1943. Using it as a second reader for chatbots started in this project. The code is [Apache-2.0](https://github.com/guzino/absence-critic/blob/main/LICENSE).
