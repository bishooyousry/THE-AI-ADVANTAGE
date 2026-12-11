# CRAFT Prompt Lab — The AI Advantage

A live, bilingual (English / العربية) team game for the **Prompting with CRAFT** chapter. One file: `index.html`.

## Publish (GitHub Pages, ~3 min)
1. Create a public repo (e.g. `craft-lab`) → **Add file → Upload files** → upload `index.html` and `.nojekyll` → Commit.
2. **Settings → Pages → Source: Deploy from a branch → main / (root) → Save.**
3. After ~1 minute open `https://<your-user>.github.io/craft-lab/`.
4. Test on the published link (not from a preview window — previews can block the live connection).

## How it works
- **Players:** name → pick one of 4 teams (♚ Kings · ♛ Queens · ♜ Rooks · ♞ Knights) → session code (the link fills it in; empty code = solo practice).
- **Stages:** 1 Decode (match each letter to its question) · 2 Spot (tag the sentences of the deck's worked prompt) · 3 Upgrade the brief ("Make me an onboarding programme…") · 4 Your turn (write a full CRAFT prompt for a new brief) · Finish.
- **Trainer:** "Trainer dashboard" link → PIN **2026** → session code + links, live **team race** (4 lanes, each team's piece moves through C-R-A-F-★), players table (open a row to read the prompt, 📽 Spotlight it on the projector), debrief panel (wrong tries per CRAFT letter), reveal/hide leaderboard (team podium), projector view, CSV export, reset/close, up to 6 sessions at once.
- **Live sync:** the free public relay ntfy.sh (no accounts, no keys). Backup: players download a result file; trainer imports it.

## Scoring (max 500)
| Stage | Points |
|---|---|
| 1 Decode | 20 per letter, −5 per wrong try (min 10) → 100 |
| 2 Spot | 20 per sentence, −5 per wrong try (min 10) → 100 |
| 3 Upgrade | 30 per letter, −10 per wrong pick (min 10) → 150. Hint "eliminate one wrong option" costs 50 coins (coins = tie-breaker) |
| 4 Your turn | 20 per field that passes its keyword rule + number 15 + guardrail 20 + ≥50 words 15 → 150 |

**Team score = average of its members' scores** (fair whatever the team size).

## Honest limits
- Stage 4 is checked by simple, visible **keyword rules**, not by AI. They do not guarantee quality — the debrief does.
- The AI outputs in stage 3 are **pre-written demonstrations**, labelled as such.
- PIN 2026 only hides the console; it is not security. The relay is public: fictional examples only, no confidential data.
- Tested: headless browser against a mock relay (35 checks: perfect run = 500, wrong answers, hints, team race, spotlight, reveal, reset, Arabic, resume after refresh, storage blocked, polling fallback). **Not tested:** the real ntfy.sh service and real devices — run the checklist below before class.

## Two-device checklist (before class)
1. Laptop: open the published link → Trainer dashboard → 2026 → copy player link.
2. Phone (mobile data): open the link → name → team → Enter. The laptop shows the player in the team lane within a few seconds.
3. Play one stage on the phone → the piece moves on the laptop.
4. Reveal leaderboard → the podium opens on the phone. Hide it.
5. Reset session → the phone shows the "session closed" note.
