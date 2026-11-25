# How it works

You ask a question. Four jobs happen, in order. They do not collapse into one.

```mermaid
flowchart TD
  ask["You ask a question"] --> draft["1. Writer writes a first answer"]
  draft --> lookup["2. Helper looks up the failure notebook"]
  lookup --> card["3. Helper fills out a report card"]
  card --> low{"Worry below 0.3?"}
  low -->|yes| keep["First answer stays. No extra warning."]
  low -->|no| fix["4. Writer fixes the answer"]
  fix --> out["You get the careful answer"]
  keep --> out
```

The notebook arrow points only at step 2. Step 1 and step 4 never see it.

## 1. Writer writes a first answer

The computer name is `generate`.

The writer sees your question only. It does not see the failure notebook. The first answer can be confident and still be based only on winners.

You can skip the rest with `--no-shield`. Then this first answer is the final answer. That is how a test compares "with the helper" and "without the helper" on the same question.

## 2. Helper looks up the failure notebook

The computer name is `retrieve`.

The notebook is the **Non-Survivor Store**. Each note says what record we have, how that record was filtered, what the winners look like, and what we know about the cases that did not show up. Every note has a source. The helper must not invent a crash that is not in the notes.

Lookup is word matching, not a magic search. Easy fact questions skip the notebook. A question that only says "Wald" or "survivorship" must not pull up unrelated startup notes.

Notes you add yourself wait in a line until a person accepts them. Until then, lookup ignores them. A team's private notes live in a separate folder on that team's computer. They are not files in the public project.

## 3. Helper fills out a report card

The computer name is `critique`.

The report card is a strict form called `Critique`. A program can read it. It has to be valid or the run stops. The helper cannot hand back a vague paragraph and call it done.

The card includes a worry score from 0 to 1 (`survivorship_risk`), what seems to be missing, and what to do next: soften the claim, ask for better data, refuse to guess, or leave the answer alone.

## 4. Writer fixes the answer, or does not

The computer name is `revise`.

If the worry score is **below 0.3**, the first answer stays. The fixer is not called. That is how "What is 2 + 2?" avoids a speech about airplanes.

If the score is 0.3 or higher, the writer gets the question, the first answer, and the report card. It still does not get the notebook. The new answer should use real facts from notes the card cited, and it should not talk about drafts, report cards, or notebooks. The reader sees a normal answer.

## Grade an answer you already have

Sometimes you do not want a new answer. You already have one, from another chatbot, and you want the report card only.

That path is `score`, or the command `--judge`. It does steps 2 and 3. It does not write a first answer, and it does not fix one.

## What the final answer is allowed to do

- Say that the famous examples are a filtered set.
- Give a count, a rate, or a named source when a note actually has one.
- Say what extra data would settle the question.
- Stay plain and short on a simple fact.

## What it is not allowed to do

- Invent a failure story that is not in the notebook.
- Paste the notebook into the answer so it sounds informed.
- Add a survivorship warning to a question that does not need one.
- Let the writer read the notebook "just this once."

## Where the pieces live

| Piece | What it is | Folder |
| --- | --- | --- |
| The forms | Question, report card, notebook note | `domain/` |
| The four steps | The loop above | `application/` |
| The words the models read | Prompt text only | `prompts/` |
| The plugs | Chatbot, notebook files, command line | `adapters/` |

A new chatbot or a new notebook is a new plug. The loop stays the same unless the shape of those plugs changes.
