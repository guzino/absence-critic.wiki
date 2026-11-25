# ▶️ Try it

Practice mode replays saved answers. No API key. No bill. It checks that the program still runs. It is **not** a score for a live chatbot.

---

## 1 · Install

You need Python.

```bash
python -m pip install absencecritic
```

## 2 · Ask one question

```bash
absencecritic --provider fixture "What works for launching a startup?"
```

`--provider fixture` means "use the saved rehearsal," not a live model.

## 3 · Compare

See the first answer with no helper:

```bash
absencecritic --provider fixture --no-shield "What works for launching a startup?"
```

See the report card:

```bash
absencecritic --provider fixture --show-critique --json "What works for launching a startup?"
```

Ask something that should stay plain:

```bash
absencecritic --provider fixture "What is 2+2?"
```

> [!TIP]
> The answer to 2 + 2 should stay a plain fact. It should not grow a paragraph about missing airplanes.

---

## 🔑 A live chatbot

A live run needs an API key on **your** machine.

Do not put the key in the wiki, in git, or in a screenshot.

The project README shows OpenAI, OpenRouter, xAI, and a local server:

https://github.com/guzino/absence-critic#cli

Copy `.env.example` in a checkout for the variable names. The key stays in the environment.

---

## 🏢 Your team's own failure notes

The notebook matters most for notes a public model has never seen.

1. Point `ABSENCECRITIC_STORE` at a folder **outside** the public project.
2. Add notes there.
3. Do not commit patient notes, employer logs, or secrets.

Guide: [eval/org_store](https://github.com/guzino/absence-critic/blob/main/eval/org_store/README.md)

---

## 🛠️ If you are changing the code

From a checkout:

```bash
python -m pip install -e ".[dev]"
python -m pytest
python eval/run_eval.py --provider fixture
```

Those commands use the rehearsal. They do not call a live model.

> [!NOTE]
> A perfect rehearsal score means the saved answers still match. It does not mean a new question was solved.

Version 0.1.x is an early release. Limits are in the [changelog](https://github.com/guzino/absence-critic/blob/main/CHANGELOG.md).
