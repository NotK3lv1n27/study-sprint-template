# Study Sprint Template

A single-file, Duolingo-style study quiz app. No build step, no server, no dependencies.

## What is included

- `index.html` — the whole app
- An **empty question bank** — add your own questions
- Multiple-choice quiz with XP, streak, sound, formula/hint button, answer explanations, profile stats and a subject radar chart
- Import from JSON (paste output from ChatGPT, Claude or any LLM)
- Progress saved in the browser with `localStorage`

## Use it

1. Open `index.html` in Chrome or Edge, or host it (GitHub Pages, Netlify Drop, Cloudflare Pages).
2. Click **Add questions**.
3. Paste a JSON array and import.

The app works from a local file, but progress is more reliable when hosted on HTTPS.

## Question format

Each question needs:

```json
{
  "subject": "ACC2023",
  "chapter": "Chapter 3",
  "question": "Which method spreads depreciation evenly?",
  "choices": ["Straight-line", "Reducing balance", "Units of production", "Sum-of-years"],
  "answer": "Straight-line",
  "explanation": "Straight-line depreciation charges the same amount each year.",
  "detail": "Optional extra context shown behind the More context button.",
  "formula": "Optional formula shown by the hint button.",
  "hint": "Optional hint for theory questions."
}
```

`answer` must exactly match one of the `choices`. Questions without choices are rejected because the app is multiple-choice only.

## Customize

Edit these constants near the top of the script:

- `SUBJECTS` — subject codes, names, emoji and colours
- `LLM_PROMPT` — the prompt copied by the import modal
- `FORMULA_RULES` — optional formula matching rules (empty by default)
- `GENERIC_HINTS` — optional fallback hints (empty by default)
- `EXAM_TIPS` — optional exam tips (empty by default; the button hides when empty)
- `SEED` and `EXTRA` — optional built-in question bank (empty by default)

## Clean-room note

This template contains **no course questions, exam tips, lecture notes, or content copied from third-party repositories**. It is plain HTML, CSS and JavaScript with no external libraries, fonts, images or build tools.

Subject codes and names are placeholders. Replace them with your own. “Study Sprint” is a working title, not a claimed trademark.

## License

MIT. See `LICENSE`.
