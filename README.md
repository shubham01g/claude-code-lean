# LEAN: build AI that's cheap to run every day

You commented "LEAN," so here's my guide.

The next big thing in AI isn't more tokens. It's fewer.

I build AI systems for businesses. The ones that last aren't "an AI doing everything". They're normal code that calls an AI only where it's actually needed.

## The idea in one line

**Use the smartest model to write the code once. Then let the code run on its own.**

Normal code doesn't burn tokens. It runs the same way every time, it has tests, and it costs almost nothing.

## The three layers

| Layer | What runs there | Cost per run |
|---|---|---|
| **1. Plain code** | Anything with a clear rule: fetching data, math, sorting, file handling, sending, scheduling | About zero |
| **2. Small AI model** | Fuzzy steps that need a bit of judgment: transcribing, tagging, pulling out a field, a yes/no call | Almost nothing, especially open-source models on your own machine |
| **3. Big model (Claude)** | Writing the code, fixing bugs, hardening it, and the truly creative or hard steps | The expensive layer, so use it rarely |

Most so-called "AI agents" are really layer 1 with a few layer 2 calls. The big model built them. It doesn't run them.

## How to build one, step by step

1. **Write the workflow down as steps.** Every single step, in plain words.
2. **Mark each step:** does it have a clear rule (code), need a little judgment (small model), or need real thinking (big model)?
3. **Ask Claude to write the code** for all the "clear rule" steps. Most steps end up here.
4. **Plug a small model into the judgment steps.** Keep its job narrow: one input, one output.
5. **Add tests.** When a test fails, *that's* when you call the big model: to fix the code, not to run the task.
6. **Run it on a schedule.** It now runs every day without burning big-model tokens.

## Two real examples from my own system

**My video editing pipeline.**
- Transcribing my recording: **Whisper**, a small open-source model, running locally on my GPU. Free.
- Finding retakes and silences, cutting the video, mixing audio: **plain Python**.
- Removing my background in reels: a small open-source model (RVM), also local.
- Claude wrote all of it. It doesn't watch my videos every day.

**My YouTube ideas engine.**
- Scraping competitor channels: a scraper API (Apify), called by a script.
- Finding the outliers (views divided by the channel's median, adjusted for age): **pure math in code**. No AI at all.
- Claude only steps in at the end, to turn the top outliers into video ideas.

## A prompt to start with

Paste this into Claude Code with one of your own workflows:

```
Here's a workflow I do every week: <describe it, step by step>.
Split it into steps. For each step, tell me if it should be
(1) plain code, (2) a small AI model, or (3) a big model like you.
Then write the code for every step marked (1), with tests.
Only use an AI call where a rule can't do the job.
```

## Rules of thumb

- If you can write the rule down, it's code.
- If a step runs a thousand times a day, it should never be the big model.
- When something breaks, ask the big model to fix the **code**, not to do the task by hand.

---

Made by [@shubham_gunjal_ai](https://instagram.com/shubham_gunjal_ai). I build AI operating systems for businesses at AriseTransform. Want one for yours? DM me on Instagram.
