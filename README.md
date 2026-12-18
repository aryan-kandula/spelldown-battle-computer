<div align="center">

<img src="assets/banner.svg" alt="WORD DUEL: The Spelldown Battle Computer, shown as glowing letter tiles on an arcade screen" width="100%">

### ▶ [**PLAY NOW**](https://aryan-kandula.github.io/spelldown-battle-computer/) ◀

**Insert coin. Crack four words. Make your opponent wish they'd studied.**

![Price](https://img.shields.io/badge/cost-0_quarters-ffb000?style=for-the-badge&labelColor=26221c)
![Single file](https://img.shields.io/badge/cabinet-1_HTML_file-3fae5f?style=for-the-badge&labelColor=26221c)
![No backend](https://img.shields.io/badge/backend-none-f4c850?style=for-the-badge&labelColor=26221c)
![Tracking](https://img.shields.io/badge/trackers-zero-4b463e?style=for-the-badge&labelColor=26221c)

</div>

---

## 🕹️ Attract mode

**Word Duel** is a retro arcade-style battle computer for two-player, multi-board spelldown games. Four boards by default, and you can set anywhere from 1 to 16. It tells you the best next guess, keeps score for both players, tracks whose turn it is, and learns the words that keep showing up.

It looks like a glossy 1980s cabinet because spelling duels deserve a cabinet.

```text
      ★  W O R D   D U E L  ★
   ╔═══════════════════════════════════╗
   ║ ┌───────────────────────────────┐ ║
   ║ │ YOU 095  > TURN: YOU  OPP 080 │ ║
   ║ │                               │ ║
   ║ │  [1]*  [2]  [3]  [4]  boards  │ ║
   ║ │                               │ ║
   ║ │   S A L E T   <- next guess   │ ║
   ║ │                               │ ║
   ║ │ ( NEXT GUESS )   ( UNDO )     │ ║
   ║ └───────────────────────────────┘ ║
   ║    == P R E S S   S T A R T ==    ║
   ║    (o)        [25c]        (o)    ║
   ╚═══════════════════════════════════╝
```

## 🪙 Insert coin (how to play)

1. **Press start** on the title screen.
2. **Type the word you played** (or want to play) into the guess box. Hit **Enter** or **Next guess**.
3. **Paint the tiles** to match what the game showed you. Tap a tile once for yellow, twice for green, a third time to reset it to gray.
4. **Log your opponent's moves.** Type their word and press **Opponent**, so every board stays accurate.
5. **Follow the ★.** The star on a board tab marks where the best move is right now.
6. **Board cracked?** Type the answer and press **Solved**. It gets saved and the board clears.

Tile colors work like the game:

| Tile | Meaning |
|:---:|---|
| ⬛ | Not in the word |
| 🟨 | In the word, different spot |
| 🟩 | Right letter, right spot |

## 🎛️ Control panel

| Button | What it does |
|---|---|
| **Next guess** | Logs your word on the current board and recomputes the best move |
| **Opponent** | Logs the word in the box as your opponent's guess |
| **Solved** | Saves the answer to your word list and finishes the board |
| **Undo** | Takes back the last move, including missed turns |
| **New** | Starts a fresh match: clears all boards, scores and turn |
| **I missed turn** | You ran out of time, so it's the opponent's move |
| **Opponent missed turn** | They let their clock run out, so it's your move again |
| **−5 / +5** | Nudge either score if the real game and the cabinet drift apart |
| **TURN › switch** | Flip whose turn it is |
| **Settings** | Nouns and verbs preference, word length (4 to 8), number of boards (1 to 16), opening word |
| **Saved** | Your personal word list: add words, back up, restore, forget |
| **How it works** | Sources and the thinking behind the suggestions |

## 🏆 Scoring table

Same points as the game, tracked automatically. Only the **first** reveal of a letter scores.

| Play | Points |
|---|:---:|
| New letter, right spot | **+15** |
| Known letter, right spot | **+10** |
| New letter, wrong spot | **+5** |
| Word solved | **+20** |

A five-letter word is worth **95** points in total (5 × 15, plus 20 for the solve).

## 🧠 Inside the cabinet

- **Expected points, not just likely words.** Every candidate guess is scored by the new points it is expected to reveal, weighted by how likely each possible answer is.
- **Probe words.** Sometimes the best move is a word that can't be the answer but uncovers more than a likely answer would. Word Duel will suggest it.
- **What the opponent could grab next.** The ★ board weighs what you gain against what your opponent could take on any board afterward.
- **Likelihood comes from three places:** how common the word is, whether it's a noun or verb (optional), and your own saved words.
- **It learns you.** Every time a word comes up (you solve it, you save it, or your opponent plays it) it counts once. More counts make it more likely to be suggested.

## 🎮 Settings and cheat codes

| Setting | Options |
|---|---|
| **Prefer nouns and verbs** | On by default: skips plurals, past tense and little words |
| **Word length** | 4, 5, 6, 7 or 8 letters |
| **Number of boards** | 1 to 16, with 4 as the default. Your choice is remembered, and changing it starts a new match (it asks you to tap twice if a match is in progress) |
| **Opening word** (5 letters) | Auto, SALET, CRANE or SLATE |

**Cheat code: back up your saved words.** Your list lives in your browser's local storage, so it stays on that device and browser. Open **Saved**, use the export box to copy your list, and paste it somewhere safe. To move to a new phone or laptop, paste it back in and restore.

## 🔌 Plug in your own cabinet

**Just play it:** open the live link above. Nothing to install.

**Run it locally:** download this repo and open `index.html` in any modern browser. The word lists are baked into the file, and the app makes no network requests apart from loading its three Google Fonts. Offline, it falls back to your system's monospace font.

**Host your own copy on GitHub Pages:**

1. Fork this repo (or upload the files to a new one).
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, pick `main` and `/ (root)`, then save.
4. Wait a minute. Your cabinet goes live at `https://aryan-kandula.github.io/spelldown-battle-computer/`.

## 🧾 Spec sheet

| | |
|---|---|
| **Cabinet** | One self-contained `index.html` (about 380 KB) |
| **Engine** | Vanilla JavaScript. No framework, no build step, no dependencies |
| **Display** | VT323, Share Tech Mono and Press Start 2P (Google Fonts) |
| **Memory** | Browser local storage, on your device only |
| **Network** | Fonts only. No analytics, no accounts, no `fetch()` |
| **Players** | 2 (you and the person you're about to beat) |
| **Boards** | 1 to 16, 4 by default |
| **Screens** | Phone and laptop |

## 🙏 Credits and fine print

- **Opening-word research:** Bertsimas and Paskov (MIT, *Operations Research*, 2025) solved Wordle exactly and found SALET to be the best first guess. The New York Times WordleBot recommends SLATE, CRANE, SLANT, CRATE and CARTE. These results are for Wordle's own rules and answer list.
- **Word data:** frequencies from the [wordfreq](https://github.com/rspeer/wordfreq) library. Nouns, verbs and inflected forms are tagged with [Princeton WordNet](https://wordnet.princeton.edu/). Lists cover 4 to 8 letters.
- **Fonts:** [VT323](https://fonts.google.com/specimen/VT323), [Share Tech Mono](https://fonts.google.com/specimen/Share+Tech+Mono) and [Press Start 2P](https://fonts.google.com/specimen/Press+Start+2P) via Google Fonts.
- **Unofficial:** Word Duel is a fan-made companion tool. It is not affiliated with, endorsed by, or connected to Plato. Plato's exact rules, word list and turn order were not verified, and turn order is tracked from the guesses you log. If the cabinet and the real game disagree, trust the game and use the ±5 buttons to catch up.
- **Author:** Built by [Aryan Kandula](https://github.com/aryan-kandula).
- **License:** [MIT](LICENSE). The embedded word data comes from the sources above and keeps their terms.

## 👾 Continue?

Found a bug? Open a **TILT report** under [Issues](../../issues/new/choose). Got an idea for a new cheat code? Open one of those too. Pull requests are welcome.

<div align="center">

**GAME OVER?** Never. Press start again. ▶

</div>
