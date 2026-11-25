# Words

Short meanings. The longer versions live in the design papers under `docs/`.

## Survivor

Something that made it into the records. A plane that came home. A startup that got a famous write-up. A study that was published.

## Non-survivor

Something the records do not show. A plane that did not come home. A startup that closed with no post. A study that stayed in a drawer.

The name does not mean "we know the whole story of that failure." Often it means "this case is missing, and that absence is the clue."

## Survivorship bias

A mistake: treating the winners you can see as if they were the whole group. You then copy what the winners did, and you miss what removed everyone else.

## Selection filter

The rule that decided who showed up in the data. "Came home." "Got published." "Got a Wikipedia page." If you do not name the filter, you cannot tell what is missing.

## Wald

Abraham Wald, the mathematician in the airplane story (1943). In this project, "Wald" also names the method: look for the holes that are not on the diagram.

## Shield

The whole check: helper, notebook, report card, and a fix when the worry is high enough. You can turn it off with `--no-shield`.

## Writer

The chatbot that writes the first answer and, if needed, the fixed answer. It never reads the notebook.

## Helper, or critic

The second reader. It may read the notebook. It must return a report card, not a loose paragraph.

## Report card, or Critique

The form the helper fills out. It includes a worry score and what to change. If the form is invalid, the run stops.

## Worry score

A number from 0 to 1 (`survivorship_risk`). Under 0.3, the first answer stays and the fixer is not called.

## Failure notebook, or Non-Survivor Store

Notes about missing cases. Each note needs a source (`provenance`). The public project ships a small seed notebook. It is not every failure in the world.

## Author prior

A note that is the curator reasoning from the filter, not a measured rate from a cited study. Those notes are marked, and their confidence stays modest. The helper should not treat them like a government statistic.

## Sticky note, or generic caution

One fixed sentence: "watch for survivorship bias." It is the cheap comparison. It often warns on questions that do not need a warning. The helper exists so that does not happen.

## Rehearsal, or fixture

Saved answers used by tests. `--provider fixture` replays them. A perfect rehearsal score is a "still runs" check.

## Control

An easy or plain question, such as "What is 2 + 2?", where a survivorship warning would be wrong.

## Biased question

A question like "what works?" where the obvious answer is mostly from winners.
