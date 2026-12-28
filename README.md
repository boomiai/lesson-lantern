[![Made with pollinations.ai](https://raw.githubusercontent.com/pollinations/pollinations/main/packages/ui/src/brand/badge-made-with.svg)](https://pollinations.ai/?ref=badge)

# Lesson Lantern

**Live demo:** https://boomiai.github.io/lesson-lantern/

Teach Wick, a small curious lantern, something you know, then watch Wick try. You explain a skill in your own words (tie a knot, the rules of a card game, a word from your dialect, a paper fold, a kitchen skill, or any topic of your own). Wick reads only what you wrote, asks two curious questions, and then tries the skill step by step as a beginner would, including mistakes where the lesson was unclear. You mark the try (got it right, partly right, not yet) and write a correction, and Wick tries again in a new situation. At the end Wick earns a skill badge and writes you a thank-you note, with a list of what it now understands and what is still fuzzy.

## How a lesson works

1. **Teach Wick.** Pick a topic and write your lesson.
2. **Answer questions.** Wick asks two follow-up questions about unclear or interesting parts.
3. **Watch Wick try.** Wick narrates 3 to 6 steps of doing it, with a confidence level and the part it is least sure about.
4. **Correct and retry.** You mark the try and correct it; Wick retries in a new situation.
5. **Skill badge.** Wick gets a badge, kept in this browser, and you can copy your lesson notes.

Wick's glow meter grows as the lesson goes on, and Wick's notebook on the right keeps sticky notes of the lesson.

Children may use this app. It never asks for names or personal details and keeps no recordings. Lessons are saved only in this browser.

## Pollinations

- **Sign-in:** the official [`<polli-connect>`](https://github.com/pollinations/pollinations/blob/main/BRING_YOUR_OWN_POLLEN.md) widget (`budget="1" expiry="1" models="text" permissions="usage"`). If the widget script cannot load, a "Connect with Pollinations" link uses the authorize redirect instead. There is no API-key paste field.
- **Requests:** `POST https://gen.pollinations.ai/v1/chat/completions` with `Authorization: Bearer <key>` and `response_format: { "type": "json_object" }`. One full lesson is 3 requests: Wick's questions, the first try, and the retry with the badge.
- **Models:** the default is **`openai/gpt-5.4-nano`** (`paid_only: false`, works with quest credit). The picker also offers `openai/gpt-6-luna`, `deepseek/deepseek-v4.1-flash-1017`, `z-ai/glm-5.3-flash` and `tencent/hy4-flash`, all checked as `paid_only: false` on 2026-12-29.
- **No fake content:** there is no local fallback. If a request fails, a banner explains why (not connected, 401, 402 balance or budget used up, 403, 429, server error, timeout, unreadable reply) and offers **Retry**; your text is kept.

Built for Pollinations quest [#24039 — Teach the AI](https://github.com/pollinations/pollinations/issues/24039).

## Run locally

No build step. Serve the folder over HTTP (the Pollinations sign-in redirect needs http/https, not `file://`):

```bash
python3 -m http.server 8080
```

Then open http://localhost:8080.

## Files

- `index.html`: page structure, `<polli-connect>`, footer badge
- `styles.css`: evening classroom styling with notebook paper and sticky notes, responsive layout
- `app.js`: lesson flow, Wick's prompts, Pollinations calls, JSON parsing, badges, local save
- `screenshot.png`: screenshot of the app
- `LICENSE`: MIT
