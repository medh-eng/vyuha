# VYUHA · व्यूह

> **Abhimanyu got in. Can you get out?**

A hidden-rank strategy game of the Indian epics. Two armies of twelve fight on battlefields
shaped like war formations — the turning **Chakravyuha** wheel, the **Padmavyuha** lotus. The sky
swaps between the hour of **Surya** and the hour of **Chandra**; formations close like jaws; every
piece you take lights a lamp of **Shakti** for four divine weapons; and **Sanjaya** tells you what
happened, the way he told the blind king.

Free, offline, no account, no tracking. One static web app — open it and play.

**Play:** <https://medh-eng.github.io/vyuha/> ·
**Today's Daily Chakravyuha:** <https://medh-eng.github.io/vyuha/#daily> ·
**The two-minute lesson:** <https://medh-eng.github.io/vyuha/#learn>

---

## What's in Chapter III — *Shakti*

| | |
|---|---|
| **Yuddh karo** | One tap from the home screen into a battle. No login wall. |
| **Pehla Yuddh** | A two-minute guided first battle: move, look, volley, strike, clear a trap, take a fort. |
| **Daily Chakravyuha** | One seeded wheel for all of India each day — 28 balanced modifiers — a streak, and a WhatsApp share card with a round-by-round grid. |
| **The fort gate** | The first blow breaks the gate; the second takes the fort. |
| **Surya & Chandra** | Every fifth round the sky turns; the side in its hour strikes at +1. |
| **Makara & Padma** | A pincer adds +1 to a strike; a guarded piece defends at +1. |
| **Shakti & astras** | Five lamps; Vayavyastra, Sammohanastra, Agneyastra, Brahmastra — each once per battle. |
| **The stage** | Clash cinematics with Devanagari verdicts, odds on the board, tap-twice strikes. |
| **Sanjaya** | Narration in Hinglish, हिन्दी or English, with 88 recorded lines. |
| **Calm pace** | One moment at a time — the move, the clash, Sanjaya's line, then the opponent. Tap to skip; Quick in Settings. |
| **Your language** | The whole interface in English, हिन्दी or मराठी (Settings). |
| **Sideways** | Turn the phone: controls move beside the board, nothing in the turn is lost; the square fields turn with it, your army on the left. |
| **Profile** | Ten painted avatars or your own photo (kept on the phone), frames, record per opponent. |
| **Opponents** | Sainik, Dronacharya and Shakuni — and they never peek at your hidden ranks or fort. |
| **Fields** | Chakravyuha, Padmavyuha, Sarvatobhadra (6 × 8), Kurukshetra (8 × 10). |
| **Titles** | Shishya → Sainik → Rathi → Atirathi → Maharathi → Atimaharathi. |

Also kept from earlier chapters: pass-and-play with a privacy curtain, three save slots and an
autosave, the intel panel and advisor, a turn clock, colour-blind and high-contrast modes,
reduced motion, keyboard play, and an installable offline app.

The full rules, the art and sound direction, the team and the decisions behind all of it:
**[`docs/DIRECTOR.md`](docs/DIRECTOR.md)**. How it should look and behave: **[`DESIGN.md`](DESIGN.md)**.
What to do next: **[`TASKS.md`](TASKS.md)**; the chapters: **[`docs/ROADMAP.md`](docs/ROADMAP.md)**.

## How to play in one screen

1. **Deploy** — twelve pieces in your own ground. Tap two cells to swap them, or pick a formation.
2. **Move or strike** — tap a piece, then a glowing cell. Strike targets show your odds; tap once
   to see them, twice to strike.
3. **Read the field** — pieces that never move are the fort or a trap. The Divyadrishti looks,
   the Dhanurdhar shoots two cells away.
4. **Mind the hour** — the sky chip shows whose hour it is and when it turns.
5. **Spend Shakti** — with nothing selected, the astra buttons are ready when their lamps are lit.
6. **Break the gate, take the fort.**

## Run it

```bash
python3 -m http.server 8080          # any static server → http://localhost:8080
```

Or open `vyuha-standalone.html` directly — a single file with the whole game inside
(`node tools/build-standalone.mjs` rebuilds it).

## Project layout

```
index.html                  app shell (screens, HUD, board, coach)
css/app.css                 design system; phone-landscape layer at the end
js/units.js                 the balance file: pieces, astras, hours, fields, opponents, scenarios
js/geometry.js              fields as cell graphs: square arenas, the wheel, the lotus
js/engine.js                pure rules engine (no DOM): gates, hours, formations, Shakti, astras
js/ai.js                    the opponents: belief model, honest fort guess, astra use
js/sanjaya.js               the narrator: every line in English, Hinglish and Hindi
js/stage.js                 cinematic beats: clash, volley, sight, gate, astra, the sky
js/game.js                  battle screen: board, input, odds, astras, AI loop, results
js/modes.js                 Pehla Yuddh, Daily Chakravyuha (catalogues I–III), sharing
js/languages.js             interface strings: English, Hindi, Marathi (built from docs/i18n/)
js/ui.js                    home, setup, codex, settings, saves, profiles
js/audio.js · js/fx.js · js/art.js · js/storage.js · js/main.js
assets/                     what the game loads: art/opt (Classic), art/pata (Painted cloth), audio, voice
masters/                    (not in git) originals as made — zips described in docs/MASTERS.md
assets/audio/               music and one-shots
                            3D pieces (GLB, STL) are in the masters zips too
DESIGN.md · TASKS.md        design rules (look, layout, motion, words) · the one working queue
data/                       JSON registers: pieces, astras, fields, sounds, art (README inside; tests/data.mjs)
docs/                       DIRECTOR, ROADMAP, HANDOFF, PACING, LANDSCAPE, LOOK, MASTERS, SOURCES; balance/, i18n/, prompts/, agents/, voice/
incoming/                   drop zone; text/ holds drafts for the next chapter
tests/                      rules, self-play, Daily, languages, assets, DOM
tools/                      standalone build, phone harnesses (shots, idle heat, robot, landscape, media),
                            Calm budget, Daily simulator, voice and strings scripts
```

## Tests

```bash
npm install                 # only for the DOM test (jsdom)
node tests/rules.mjs        # 121 rule checks, including every Chapter III layer
node tests/selfplay.mjs 60  # AI-vs-AI battles on all four fields
node tests/daily.mjs        # Daily catalogues, IST rollover, seeded AI
node tests/languages.mjs    # 251-key Hindi/Marathi catalogues
node tests/ui.mjs           # boots index.html in jsdom: home, battle, Calm pace, astras, lesson, daily
node tests/data.mjs         # data/ registers match the code and the files on disk
```

Browser harnesses (need Chromium; set `CHROMIUM_PATH`): `tools/shots.mjs`, `tools/perf-idle.mjs`,
`tools/playtest-bot.mjs`, `tools/landscape.mjs`, `tools/media-qa.mjs`. The full list is in `AGENTS.md`.

## Making things for the game

| You want to make… | Read |
|---|---|
| images | [`docs/prompts/ART.md`](docs/prompts/ART.md) |
| 3D pieces and renders | [`docs/prompts/3D.md`](docs/prompts/3D.md) |
| music and sound effects | [`docs/prompts/AUDIO.md`](docs/prompts/AUDIO.md) |
| Sanjaya's voice | [`docs/prompts/VOICE.md`](docs/prompts/VOICE.md) |
| tasks for ChatGPT | [`docs/agents/CHATGPT.md`](docs/agents/CHATGPT.md) |
| tasks for Sarvam AI | [`docs/agents/SARVAM.md`](docs/agents/SARVAM.md) |

Drop the results in [`incoming/`](incoming/README.md).

## Respect

No deity is ever a playing piece; nothing holy is captured. Astras are invoked and shown as their
element. The full charter is in `docs/DIRECTOR.md` §6.

## Privacy

There is no backend. Profiles, saves, settings and Daily results live in this browser's
`localStorage`. Use **Export backup** on the home screen to move them to another device.

## Licence

MIT — see `LICENSE`.

## Publisher and support

- **Publisher:** Medhaneeka Healthcare Private Limited, Nagpur, India — brand **Medhaneeka Games**
- **Support email:** support@medhaneekahealthcare.in — use this one address everywhere: the Google Play listing (developer contact), the privacy policy, any in-game "Contact us" or credits screen, and replies to players.
- **Website:** https://games.medhaneekahealthcare.in/ — the game's page and its privacy policy live there (privacy policy address: `https://games.medhaneekahealthcare.in/privacy-<game>.html`). Nothing about the game goes on the website before it is published on Google Play.
