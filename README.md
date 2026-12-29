# DeutschHub — German B1.1 Study Hub

**Live site:** https://b1hub.netlify.app/

An interactive, single-file web app that helps learners master German at the **B1.1** level. It bundles all 9 course units, a 12-week study plan, timed quizzes, printable reference sheets, and built-in text-to-speech — all in one `index.html` with no build step or backend required.

The interface is available in **German (DE), English (EN), and Spanish (ES)**, switchable on the fly.

---

## Features

- **9 complete course units** covering vocabulary, grammar, monologues, and dialogues.
- **Vocabulary flashcards** with 3D flip animation, shuffle, and prev/next navigation, plus a searchable table view.
- **Grammar tables** with highlighted example sentences (highlights can be toggled off).
- **Monologues & dialogues** with German audio playback via the Web Speech API.
- **12-week (3-month) study timeline** with checkable weekly tasks and an overall progress bar.
- **10-minute unit quizzes** — 10 questions, 3 answer choices (A/B/C), live countdown timer, auto-submit on timeout, best-score tracking, and a detailed answer review.
- **Printable downloads** — a complete vocabulary list (216 words) and a full grammar sheet for Units 1–9, downloadable as print-friendly HTML or saved as PDF.
- **Local progress saving** — completion status and quiz scores persist in `localStorage` (no account needed).
- **Responsive design** with a mobile-friendly navigation bar and unit quick-jump pills.

---

## Course Units

| Unit | Theme | Grammar Focus |
|------|-------|---------------|
| 1 | Beziehungen fern und nah | Verbs with prepositions, prepositional pronouns |
| 2 | Teilen und tauschen | Infinitive with *zu*, temporal prepositions |
| 3 | Von Kochboxen, Diäten und Foodies | Adjectives after zero article, *obwohl*, *brauchen + zu* |
| 4 | Wir und unsere Umwelt | Konjunktiv II, conditional sentences |
| 5 | Arbeitsfreude, Arbeitsstress | n-Deklination, polite modal requests |
| 6 | Hilfe: im Krankenhaus und im Alltag | Passive voice, verb *lassen* |
| 7 | Gut informiert | Präteritum, *seit(dem)* & *bevor* clauses |
| 8 | Geschichte und Politik | Genitive, *trotz/wegen*, *damit* & *um ... zu* |
| 9 | Reisen und erleben | Verbs with prepositions, relative clauses, infinitive with *zu* |

---

## Tech Stack

- **HTML5 / CSS3 / vanilla JavaScript** — everything lives in a single `index.html` file.
- **Tailwind CSS** (via CDN) for styling.
- **Google Fonts** — Inter and Press Start 2P.
- **Web Speech API** (`SpeechSynthesis`) for German audio.
- **localStorage** for persisting progress and quiz scores.

No frameworks, package managers, or server are needed.

---

## Getting Started

1. Clone or download the repository:
   ```bash
   git clone https://github.com/rnryback/deutschhub.git
   ```
2. Open `index.html` directly in a modern browser.

> **Tip for audio:** If text-to-speech doesn't play (especially on iPhone/iPad), turn off Silent Mode and open the file directly in Safari or Chrome rather than an in-app browser or file preview.

***

## Usage

- **Home** — browse all 9 units and jump into lessons.
- **Unit view** — switch between Vocabulary, Grammar, Monologue, and Dialogue tabs.
- **12-Week Plan** — check off completed weeks to track your progress.
- **Quizzes** — take a timed 10-minute test per unit and review your answers.
- **Printables** — download or print the full vocabulary and grammar sheets.

Use the **DE / EN / ES** switcher in the header to change the interface language.

***

## Project Structure

```text
deutschhub/
├── index.html # The entire application (UI, data, and logic)
└── README.md
```

***

## Data & Content

All course data — units, vocabulary, grammar rules, monologues, dialogues, and quiz questions — is stored as JavaScript objects inside `index.html` (`UI_TEXT`, `TIMELINE_DATA`, `UNITS`, and `QUIZZES`). This makes it easy to extend or translate content without a database.

***
