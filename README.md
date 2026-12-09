<div align="center">

# ⚡ DebateDojo — AI Debate Sparring Partner

**Pick a topic. Pick a side. Spar with a judge that rebuts you, scores you live, flags your fallacies — and occasionally cheats so you can catch it.**

![static single file](https://img.shields.io/badge/static-single_file-4F46E5) ![no dependencies](https://img.shields.io/badge/dependencies-0-141413) ![no build step](https://img.shields.io/badge/build-none-D8F34E) ![vanilla](https://img.shields.io/badge/vanilla-JS_%2B_CSS-4F46E5)

*Screenshots — the trap moment, the live scoreboard, and the final verdict card:*

| The wow moment | Verdict card |
| --- | --- |
| ![The judge walks into a trap and the referee flags the fallacy live](docs/screenshot-trap.png) | ![Final verdict card with winner, strongest and weakest rounds, and three tips](docs/screenshot-verdict.png) |

![Setup panel — six topic cards, side picker, three judge moods, one big start button](docs/screenshot-setup.png)

</div>

---

## Why this exists

Debaters, MBA and civil-services aspirants, and interview candidates all need the same thing: **reps**. Someone to argue against, honest scoring, and specific feedback. DebateDojo is a sparring partner you can open in any browser — no account, no server, no install — that plays the judge and makes you better turn by turn.

## Who it's for

- **School & college debaters** — practice rebuttal structure and timing
- **MBA / UPSC-style interview candidates** — pressure-test answers against a hostile panel persona
- **Teachers & debate clubs** — one file, projectable, zero setup, runs offline
- **Anyone** who wants to think and speak more clearly

## What it does

| Feature | Detail |
| --- | --- |
| 🎯 **Setup** | 6 curated topics, *Surprise me* dice, or type **any custom motion** (a generic debate engine handles it) · choose For/Against · 3 difficulty personas |
| 🥊 **Turn-based debate** | Judge opens, you argue, the judge rebuts — quoting your actual words — and advances fresh arguments every other round |
| 📊 **Live scoreboard** | Logic · Evidence · Clarity · Persuasion, updated after every turn with delta chips (`+9 Evidence`, `−2 Clarity`). Strong rounds visibly push the judge's score down |
| 🚩 **Fallacy detector** | 13 fallacies flagged on **both sides** of the floor, each with a one-line explanation. Vague citations ("studies show…" with no number) get a warning too |
| ⚡ **Trap the Judge** | The wow moment — see below |
| 🏆 **Final verdict card** | Winner stamp, your strongest and weakest round (quoted, with why), and **three tips targeted at your weakest axes** |
| 🔊 **Voice** | The judge reads key moments aloud (browser speech synthesis — three modes: Key moments / Everything / Off) |

### ⚡ The wow moment: Trap the Judge

From round 2, the **Trap the judge** button unlocks (2-turn cooldown). The judge serves a *deliberately flawed* argument — and the referee instantly:

1. flags the fallacy **by name** with a one-line explanation,
2. rebuts it **aloud** via speech synthesis,
3. shifts the scoreboard live (**you +8 Logic, judge −6 Persuasion**).

Ruthless mode goes further: Razor sometimes sneaks a real fallacy into ordinary replies — catch it and name it for the point.

### The three judges

| Persona | Mood | Behaviour |
| --- | --- | --- |
| **Coach Cam** | Friendly · Calm | Warm, encouraging, still rigorous — best for first rounds |
| **Ms. Vale** | Tough · Blunt | Crisp and demanding; punishes vagueness — tournament feel |
| **Razor** | Ruthless · Brutal | Blunt counters, injects fallacies to catch, keeps a higher baseline score |

## Quick start

No dependencies, no build step. One file.

```bash
# option 1 — just open it
open debate-sparring-partner.html        # macOS
xdg-open debate-sparring-partner.html    # Linux
start debate-sparring-partner.html       # Windows

# option 2 — serve it (nicer URLs, same result)
python3 -m http.server 8000
# → http://localhost:8000/debate-sparring-partner.html
```

**Controls:** `Ctrl/⌘ + Enter` sends your argument · sentence-starter chips feed you scaffolds (*For example…*, *It is true that… but*) · everything works on a 375 px phone.

## How it works

```
┌────────────────────────────── FRONTEND (UI) ──────────────────────────────┐
│  Setup panel · Transcript arena · Composer · Live scoreboard · Verdict    │
│  Dock nav (section jump) · scroll progress · custom cursor · TTS toggle   │
└───────────────────────────────────┬───────────────────────────────────────┘
                                    │  DebateAPI — async, typed, latency-simulated
┌───────────────────────────────────▼───────────────────────────────────────┐
│  BACKEND (in-page engine)                                                 │
│   ContentPack      6 topic packs + generic engine for custom motions      │
│   FallacyDetector  13 rule-based detectors + weak-evidence hints          │
│   ScoreEngine      4-axis turn analysis, EMA smoothing, judge pressure    │
│   TrapService      deliberately flawed arguments with known labels        │
└───────────────────────────────────────────────────────────────────────────┘
```

### The backend boundary

Everything behind the UI talks to **one object** — `DebateAPI` — four async methods with request/response shapes:

```js
DebateAPI.start({ topic, customTopic, side, diff })   → { opening, judgePersona }
DebateAPI.submit({ text })                            → { user, judgeReply, injected, scores }
DebateAPI.trap()                                      → { trap, scores }
DebateAPI.verdict()                                   → { verdict }
```

The UI never touches engine internals. So porting to Next.js + TypeScript is a mechanical swap — keep the signatures, replace the bodies:

```ts
// app/api/debate/submit/route.ts  (sketch)
export async function POST(req: Request) {
  const { text, state } = await req.json();
  const analysis = await judgeModel.rebut(text, state); // real LLM call
  return Response.json({ user: analysis.userTurn, judgeReply: analysis.reply });
}
```

…and every component keeps working unchanged. That was a design requirement, not an accident.

### Scoring model (short version)

- Each turn is analysed on **four axes** — connective density and structure (Logic), numbers/sources/examples (Evidence), sentence length and repetition (Clarity), rhetorical moves like concession–rebuttal and impact lines (Persuasion).
- Turn scores are smoothed into the scoreboard with an **exponential moving average**, so one lucky round can't spike the chart.
- Your movement **pressures the judge**: the judge's score drifts down by half of your delta — and drifts back up on its own turns. Each difficulty sets a different judge baseline, so Razor starts ~15 points ahead and you have to earn it.
- The verdict's strongest/weakest rounds use a weighted composite (Logic 30% · Evidence 25% · Persuasion 25% · Clarity 20%), and the three tips are selected from your two weakest axes plus your most-flagged fallacy.

### Fallacies detected

| Attack | Distortion | Evidence | Distraction |
| --- | --- | --- | --- |
| Ad Hominem | Strawman | Hasty Generalization | Whataboutism |
| — | False Dilemma | Anecdotal Evidence | Appeal to Popularity |
| — | Slippery Slope | Cherry-Picking | Burden Shift |
| — | Circular Reasoning | *vague-citation hint* | Appeal to Tradition |
| — | Appeal to Emotion | | |

## Content packs

Six topics ship fully scripted (both sides: opening, argument bank, rebuttals keyed to *how you argue* — evidence / anecdote / moral / economic / generic), each with its own judge trap:

**Social media does more harm than good** · **Homework should be abolished** · **AI will create more jobs than it destroys** · **University degrees are worth the cost** · **Cash should be abolished** · **Voting should be mandatory**

Type any other motion and the **generic engine** takes over: mechanism challenges, who-bears-the-cost, second-order effects — the moves a real coach runs. Adding a topic = one object in the content pack.

## Design notes

<img src="docs/screenshot-mobile.png" width="280" alt="DebateDojo running at 375px — transcript, coach note and composer" align="right">

- **Minimal neo** — paper background with a dot grid, ink borders, hard offset shadows, lime highlighter, indigo primary. System fonts only, so the file stays self-contained.
- **Cursor-responsive** — a trailing ring reacts to interactive elements (auto-disabled on touch devices), plus a soft cursor-following glow on the background.
- **Highlighted section bar** — a fixed dock (Setup · Arena · Scoreboard · Verdict) tracks your scroll position, flashes when a section updates, and jumps anywhere with smooth scroll; a progress bar rides the top edge.
- **375 px-first** — single-column collapse, clamp() typography, scrollable dock; verified with zero horizontal overflow.
- Honors `prefers-reduced-motion`.

## Verified

- ✅ `node --check` clean · 24-assertion headless engine smoke test (scoring, fallacy flags, trap shifts, verdict generation, custom-topic path)
- ✅ Full browser click-through at 1440 px: setup → multi-round debate → trap → verdict
- ✅ 375 px: zero horizontal overflow at every stage
- ✅ No console errors, no external network requests, works fully offline

## Repo layout

```
.
├── debate-sparring-partner.html   # the whole app (rename to index.html if you like)
├── README.md
├── docs/
│   ├── screenshot-setup.png
│   ├── screenshot-trap.png
│   ├── screenshot-verdict.png
│   └── screenshot-mobile.png
└── LICENSE                        # pick one (MIT is a good default) — your call
```

## Roadmap

- [ ] Real LLM backend behind `DebateAPI` (see the migration sketch above)
- [ ] Topic packs contributed as JSON files
- [ ] Export the transcript + verdict card as PDF/PNG
- [ ] Two-player mode: human vs human, app referees and scores
- [ ] Speaker-notes mode for interview prep (STAR-format prompts)

## Credits & licence

Built as a fully functional front-end prototype: a deterministic sparring engine (no API keys, no network) behind an LLM-ready boundary, designed to swap onto a Next.js + TypeScript + Tailwind + shadcn/ui stack without UI changes.

Licence: your choice — MIT is a good default; add a `LICENSE` file before going public.
