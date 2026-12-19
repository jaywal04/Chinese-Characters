---
name: quizindie-import
description: >-
  How to write QuizIndie import files: the exact JSON format for quizzes
  (multiple choice, true/false, fill-in-the-blank, select-all) and flashcard
  decks, with character limits, supported Markdown, card-to-card links and
  per-session plan caps. Use this whenever the user asks for a quiz, flashcards,
  a deck or study cards to import into QuizIndie, or asks to create or edit a
  deck JSON in this repo (such as a new Mandarin Sentence Builder deck or the
  50 Essential Characters deck), even if QuizIndie is not named.
---

# QuizIndie Import Style Guide

This is a document on how to properly format and style quiz or flashcard in a single JSON file. Be sure to follow the user's request while following these guides to properly structure the JSON file.

---

## Before you start — ask the user

Before generating the JSON, ask the user the questions below so the result is tailored to what they actually need. **Skip any question they've already answered in their prompt** — only ask what's still missing, and ask them all at once. The questions are **optional**: if the user skips some or all of them, don't block — generate the most useful quiz/flashcards you can from the material and context they provided, using sensible defaults.

1. **How many** questions / flashcards do they want? (Keep it within their plan's per-session cap — see rule 7 below.)
2. **Emojis?** Would they like emojis included to enhance engagement and visual appeal?
3. **Style/format?** Is there a specific style they want — e.g. exam prep, scenario/case-based, definition recall, conceptual understanding, quick review, etc.?
4. **Anything else worth clarifying for this material**, for example:
   - **Difficulty mix** — mostly easy, balanced, or challenging?
   - **Question types** (quiz only) — multiple choice, true/false, fill-in-the-blank, select-all, or a mix?
   - **Focus** — specific topics, chapters, or subtopics to emphasize or avoid?
   - **Extras** — include hints and/or per-choice explanations? (See rules 10–11.)
   - **Language/tone** — the language to write in, and formal vs casual phrasing.

If the user doesn't answer some of these, infer reasonable choices from their material and stated goal rather than asking again.

---

## Rules and gotchas

1. The top-level `"type"` field must be exactly `"quiz"` or `"flashcard"` — the import will be rejected otherwise.
2. For `select_all`, the strings in `select_all_correct` must **exactly match** (case-sensitive) the strings in `options`.
3. For `true_false`, always use `["True", "False", "", ""]` as options and `correct_index` of `0` (True) or `1` (False).
4. `difficulty` is optional but recommended. Omitting it defaults to `"medium"`.
5. The file must be valid JSON — no trailing commas, no JavaScript-style comments.
6. Unknown or extra fields are silently ignored by the importer.
7. Size the file to how many the user can study in one session (their plan's per-session cap), unless they ask for more:
   - **Free:** up to 50 questions or 50 flashcards per session.
   - **Pro:** up to 800 questions or 800 flashcards per session.
   - A file may contain more than this, but a single study session only plays up to the user's plan cap.
8. **Markdown is supported** in question, explanation, hint, and card text fields. Supported syntax:
   - Both quiz and flashcard: `**bold**`, `_italic_`, `++underline++`, `` `inline code` ``, fenced code blocks
   - Flashcard only: `# Heading`, `## Subheading`, `~~strikethrough~~`, bullet and numbered lists, and Markdown tables
   - Option/choice text (MCQ, select-all): **plain text only** — no Markdown
   - **Never backslash-escape Markdown characters.** Write the character itself. JSON forces you to double every backslash, so what actually reaches the renderer is a Markdown escape: a backslash-escaped backtick prints as a plain backtick and the code styling silently disappears — it looks right in the JSON and wrong on the card. Same for `\*`, `\_` and `\#`; write `*`, `_` and `#` directly.
   - **`++underline++` rules.** Open and close on the **same line** — a run never spans a line break. The run ends at the **first** `++` that follows, so never nest one underline inside another, and never leave a stray unmatched `++` (it renders as two literal plus signs). A single `+` inside a run is fine: `++Apple + Apple = 2 Apples++`. Bold, italic and inline code inside a run all work: `` ++use the `show interface` command++ ``. Do not put a `+` immediately after the opening marker — `+++text+++` reads as a literal `+`, then `++text++`, then another `+`.
9. **Character limits are enforced on import** — text beyond the limit is silently truncated. Stay within the limits shown in the tables below.
   - **Leave wiggle room:** you can't count characters exactly, so treat each limit as a hard ceiling and aim for **at most ~85–90% of it** (e.g. for a 500-char field, stay under ~425). Text that lands over the limit gets cut off mid-sentence with no warning.
   - Question stem: 500 chars · Explanation: 500 · Hint (quiz): 150
   - MCQ / select-all option text: 200 · Fill-blank answer: 100 · Per-choice explanation: 500
   - Flashcard front: 400 · Flashcard back: 1,500 · Flashcard hint: 150
10. Ideally, include hints (quiz and flashcard) and answer choice explanations (quiz) for better learning experience. But if the user does not request them, omit them. 
11. **Tables are flashcard-only.** Quiz fields do not render Markdown tables (the syntax shows as raw text), so never put a table in a quiz question, explanation, or hint. On flashcards, avoid tables unless they genuinely make the card clearer and more concise; if the user asks for tables, use them but keep them small and don't go overboard unless the user says so.
---

## Quiz JSON format

### Top-level structure

```json
{
  "type": "quiz",
  "quiz_name": "My Quiz Title",
  "questions": [ ... ]
}
```

| Field | Required | Notes |
|-------|----------|-------|
| `type` | ✓ Required | Must be exactly `"quiz"` |
| `questions` | ✓ Required | Array of question objects (see below) |
| `quiz_name` | Optional | Sets the deck name inside the builder |

### Common fields — every question

| Field | Required | Max chars | Notes |
|-------|----------|-----------|-------|
| `type` | ✓ Required | — | `"multiple_choice"`, `"true_false"`, `"fill_blank"`, or `"select_all"` |
| `question` | ✓ Required | **500** | The question text. Markdown is supported (bold, italic, inline code, code blocks). |
| `difficulty` | Optional | — | `"easy"`, `"medium"`, or `"hard"` — defaults to `"medium"` |
| `explanation` | Optional | **500** | Shown to the learner after they answer. Markdown supported. |
| `hint` | Optional | **150** | Shown when hints are enabled during play. Markdown supported. |

### multiple_choice and true_false

| Field | Required | Max chars | Notes |
|-------|----------|-----------|-------|
| `options` | ✓ Required | **200 per option** | Array of 4–6 plain-text strings (multiple_choice). For true_false always use `["True", "False", "", ""]`. Keep options short — no Markdown. |
| `correct_index` | ✓ Required | — | Zero-based index of the correct option (0 = A, 1 = B, … up to 5 = F) |
| `option_explanations` | Optional | **500 per entry** | Array of strings — one brief explanation per choice. Markdown supported. |

### fill_blank

| Field | Required | Max chars | Notes |
|-------|----------|-----------|-------|
| `fill_answer` | ✓ Required | **100** | The accepted answer string (AI-graded, not exact match). Keep it short — a word or brief phrase. |

### select_all

| Field | Required | Max chars | Notes |
|-------|----------|-----------|-------|
| `options` | ✓ Required | **200 per option** | Array of plain-text choice strings (max 6 for new questions; older exports with more are still accepted). No Markdown. |
| `select_all_correct` | ✓ Required | — | Array of the correct choices — values must **exactly** match strings in `options` |
| `option_explanations` | Optional | **500 per entry** | Array of strings — one explanation per option, same order as `options`. Markdown supported. |

### Complete quiz example

The example below deliberately mixes valid variants so you can see what's allowed: three of each question type; 4-, 5-, and 6-option questions; entries with and without `hint`, `explanation`, `difficulty`, and `option_explanations`; and plain vs Markdown-styled text (quiz-supported subset only). Every combination shown is valid — match the mix to the user's request.

```json
{
  "type": "quiz",
  "version": 1,
  "exported_at": "2026-01-01T00:00:00.000Z",
  "quiz_name": "Moon Landing Quiz Sample",
  "questions": [
    {
      "type": "multiple_choice",
      "question": "What was the name of the landing site where Apollo 11 touched down on July 20, 1969?",
      "difficulty": "easy",
      "options": [
        "Sea of Tranquility",
        "Sea of Serenity",
        "Ocean of Storms",
        "Sea of Clouds"
      ],
      "correct_index": 0,
      "explanation": "Apollo 11 landed in the Sea of Tranquility (Mare Tranquillitatis), a flat volcanic plain on the near side of the Moon.",
      "hint": "Think of a calm, peaceful geographic name on the lunar surface."
    },
    {
      "type": "multiple_choice",
      "question": "How many Apollo missions successfully landed astronauts on the Moon?",
      "difficulty": "hard",
      "options": [
        "4",
        "5",
        "6",
        "7"
      ],
      "correct_index": 2,
      "option_explanations": [
        "Incorrect — only 4 landings is too few; Apollo had more successful missions.",
        "Incorrect — Apollo 13 had to abort its landing; 5 does not reflect the actual total.",
        "Correct! Apollo 11, 12, 14, 15, 16, and 17 each successfully landed on the Moon.",
        "Incorrect — Apollo did not complete 7 landings; the program ended with Apollo 17 in 1972."
      ],
      "explanation": "Six Apollo missions landed on the Moon from 1969 to 1972. Apollo 13 aborted its landing after an oxygen tank exploded.",
      "hint": "Count the missions from Apollo 11 through 17, remembering one had to abort."
    },
    {
      "type": "multiple_choice",
      "question": "Which formula gives the **escape velocity** from a body of mass `M` and radius `r`?",
      "difficulty": "medium",
      "options": [
        "v = sqrt(2GM / r)",
        "v = sqrt(GM / r)",
        "v = 2GM / r",
        "v = GM / r^2",
        "v = sqrt(GM / 2r)",
        "v = G * M * r"
      ],
      "correct_index": 0,
      "explanation": "Set kinetic energy equal to gravitational potential energy:\n\n```\n1/2 mv^2 = GMm/r  ->  v = sqrt(2GM/r)\n```\n\nFor the Moon this is about _2.38 km/s_ — roughly ++five times lower++ than for Earth."
    },
    {
      "type": "true_false",
      "question": "Neil Armstrong was the first human being to walk on the Moon.",
      "difficulty": "easy",
      "options": [
        "True",
        "False",
        "",
        ""
      ],
      "correct_index": 0,
      "explanation": "Neil Armstrong stepped onto the lunar surface first on July 20, 1969, as commander of Apollo 11.",
      "hint": "He was the mission commander of Apollo 11."
    },
    {
      "type": "true_false",
      "question": "Michael Collins walked on the lunar surface as part of the Apollo 11 crew.",
      "difficulty": "medium",
      "options": [
        "True",
        "False",
        "",
        ""
      ],
      "correct_index": 1,
      "option_explanations": [
        "Incorrect — Collins was the Command Module Pilot and remained in lunar orbit throughout the surface mission.",
        "Correct! Collins orbited the Moon aboard Columbia while Armstrong and Aldrin explored the surface below.",
        "",
        ""
      ],
      "explanation": "Collins orbited the Moon in the Command Module, Columbia, while Armstrong and Aldrin descended in the Lunar Module, Eagle.",
      "hint": "There were three crew members on Apollo 11, but only two descended to the surface."
    },
    {
      "type": "true_false",
      "question": "The same side of the Moon always faces Earth because the Moon does not rotate.",
      "options": [
        "True",
        "False",
        "",
        ""
      ],
      "correct_index": 1
    },
    {
      "type": "fill_blank",
      "question": "The Apollo missions collectively returned over ___ kilograms of lunar rock and soil to Earth.",
      "difficulty": "medium",
      "fill_answer": "380",
      "explanation": "More than 380 kg of lunar material was returned across six Apollo missions, providing decades of scientific research.",
      "hint": "Think of a number greater than 300."
    },
    {
      "type": "fill_blank",
      "question": "The first spacecraft to make a successful soft landing on the Moon was ___, in February 1966.",
      "difficulty": "easy",
      "fill_answer": "Luna 9",
      "explanation": "Luna 9 was a Soviet spacecraft that became the first to make a successful soft landing on the Moon and transmit photographs from the surface."
    },
    {
      "type": "fill_blank",
      "question": "At the ++L1++ _Lagrange point_ between the Earth and the Moon, the gravitational pulls on a spacecraft are in ___.",
      "difficulty": "hard",
      "fill_answer": "balance",
      "explanation": "At L1 the two pulls balance (equilibrium), so a spacecraft can hold position with very little fuel. Answers like \"equilibrium\" are also accepted — fill-in answers are AI-graded, not exact-matched.",
      "hint": "One word — think equilibrium."
    },
    {
      "type": "select_all",
      "question": "Select all that apply: Which of the following statements about the Apollo program are correct?",
      "difficulty": "hard",
      "options": [
        "12 astronauts walked on the Moon",
        "Apollo 11 landed in 1969",
        "Michael Collins walked on the lunar surface",
        "Apollo included 6 successful crewed lunar landings"
      ],
      "select_all_correct": [
        "12 astronauts walked on the Moon",
        "Apollo 11 landed in 1969",
        "Apollo included 6 successful crewed lunar landings"
      ],
      "explanation": "Michael Collins piloted the Command Module in lunar orbit and did not walk on the surface.",
      "hint": "Think carefully about who stayed behind in lunar orbit during Apollo 11."
    },
    {
      "type": "select_all",
      "question": "Select all that apply: Which of the following are stated goals of NASA's Artemis program?",
      "difficulty": "medium",
      "options": [
        "Return humans to the Moon",
        "Build a sustainable lunar presence",
        "Complete the first crewed Moon landing in history",
        "Use the Moon as a stepping stone for future Mars exploration"
      ],
      "select_all_correct": [
        "Return humans to the Moon",
        "Build a sustainable lunar presence",
        "Use the Moon as a stepping stone for future Mars exploration"
      ],
      "option_explanations": [
        "Correct — Artemis aims to return astronauts to the lunar surface, including the first woman and first person of color.",
        "Correct — a key Artemis goal is establishing a long-term, sustainable human presence on and around the Moon.",
        "Incorrect — the first crewed Moon landing was Apollo 11 in 1969; Artemis is a return mission.",
        "Correct — the Moon serves as a proving ground for deep-space technology before eventual crewed Mars missions."
      ],
      "explanation": "Artemis is NASA's program to return humans to the Moon with new goals: sustained exploration and preparation for eventual crewed Mars missions.",
      "hint": "Remember that humans have already walked on the Moon during the Apollo era."
    },
    {
      "type": "select_all",
      "question": "Select all that apply: Which of these bodies have humans walked on?",
      "difficulty": "easy",
      "options": [
        "Earth",
        "The Moon",
        "Mars",
        "Venus",
        "Titan"
      ],
      "select_all_correct": [
        "Earth",
        "The Moon"
      ]
    }
  ]
}
```

---

## Flashcard JSON format

### Top-level structure

```json
{
  "type": "flashcard",
  "deck_name": "My Deck Title",
  "cards": [ ... ]
}
```

| Field | Required | Notes |
|-------|----------|-------|
| `type` | ✓ Required | Must be exactly `"flashcard"` |
| `cards` | ✓ Required | Array of card objects (see below) |
| `deck_name` | Optional | Sets the deck name inside the builder |

### Card fields

| Field | Required | Max chars | Notes |
|-------|----------|-----------|-------|
| `front` | ✓ Required | **400** | Front side text (question / term). Full Markdown supported: bold, italic, underline (`++text++`), strikethrough, headers, code blocks. |
| `back` | ✓ Required | **1,500** | Back side text (answer / definition). Same Markdown support as front. |
| `difficulty` | Optional | — | `"easy"`, `"medium"`, or `"hard"` |
| `hint` | Optional | **150** | Shown when hints are enabled during play. Markdown supported. |
| `nickname` | Optional | 48 | Short id for this card so other cards can link to it. Lowercase letters, digits, `-` and `_` only. Keep them unique within the deck — duplicates are accepted rather than rejected, but a link then opens whichever matching card comes first. |

### Linking cards to each other (card references)

A card's **front or back** can link a term to another card in the same deck. Readers tap the link
and that card opens in a popup, so they can check a term they forgot without losing their place.

Write a link exactly like a Markdown link, but point it at a card's `nickname` using `card:`:

```
Unlike [mitosis](card:mitosis), meiosis produces four cells.
```

Rules to follow when writing these:

- **Give every card a `nickname`** so any card can be linked to.
- **Only link a term to a card that genuinely defines it.** A link to a card that merely mentions
  the word is worse than no link — it opens something unhelpful and the reader cannot tell why.
- **Link the first mention only**, once per card. Do not link a card to itself.
- Links work in `front` and `back` only — **not** in `hint`.
- A link whose `nickname` does not exist in the deck simply shows as ordinary text, so a typo is
  harmless but useless. Double-check the nickname you point at.
- Do **not** use this syntax for web links. Ordinary links are shown as plain text.

Unless the user says otherwise, add these links wherever one card genuinely explains a term used on
another. If the user asks for no links, still include `nickname` on each card and write no `card:`
links at all.

### Complete flashcard example

The example below deliberately mixes valid variants so you can see what's allowed: cards with and without `hint` and `difficulty`; plain text; inline styling (bold, italic, underline, inline code); flashcard-only Markdown (headings, bullet and numbered lists, strikethrough, a small table); and a fenced code block. Every combination shown is valid — match the mix to the user's request.

```json
{
  "type": "flashcard",
  "version": 1,
  "exported_at": "2026-01-01T00:00:00.000Z",
  "deck_name": "Moon Landing Flashcards Sample",
  "cards": [
    {
      "nickname": "first-landing",
      "front": "What year did humans first land on the Moon?",
      "back": "1969 — Apollo 11 touched down on July 20, 1969, in the Sea of Tranquility.",
      "difficulty": "easy",
      "hint": "Think of the height of the space race between the US and the Soviet Union."
    },
    {
      "nickname": "first-walkers",
      "front": "Who were the first two humans to walk on the Moon?",
      "back": "Neil Armstrong and Buzz Aldrin, during the [Apollo 11 landing](card:first-landing) in July 1969.",
      "difficulty": "easy"
    },
    {
      "front": "What does **TLI** stand for in an Apollo mission plan?",
      "back": "**Trans-Lunar Injection** — the engine burn that sent the spacecraft from _Earth orbit_ onto a ++trajectory toward the Moon++. Flight controllers called the go/no-go decision `Go for TLI`.",
      "nickname": "tli",
      "difficulty": "medium",
      "hint": "It is the burn that leaves Earth orbit."
    },
    {
      "front": "What were the three modules of an Apollo spacecraft?",
      "back": "## Apollo spacecraft\n- **Command Module** — crew cabin for launch and re-entry\n- **Service Module** — engine, power, and life support\n- **Lunar Module** — two-stage lander that carried two astronauts to the surface",
      "difficulty": "medium"
    },
    {
      "front": "In order, what were the main phases of an Apollo lunar landing mission?",
      "back": "1. Launch and Earth orbit\n2. [Trans-Lunar Injection](card:tli)\n3. Lunar orbit insertion\n4. Lunar Module descent and surface stay\n5. Ascent, rendezvous, and return to Earth",
      "difficulty": "hard",
      "hint": "Start on the launch pad and end with splashdown."
    },
    {
      "front": "Name the landing sites of Apollo 11, 15, and 17.",
      "back": "| Mission | Year | Landing site |\n| --- | --- | --- |\n| Apollo 11 | 1969 | Sea of Tranquility |\n| Apollo 15 | 1971 | Hadley-Apennine |\n| Apollo 17 | 1972 | Taurus-Littrow |",
      "difficulty": "hard",
      "hint": "The first one is the famous \"Tranquility Base\"."
    },
    {
      "front": "Did the Apollo Guidance Computer have more memory than a modern phone?",
      "back": "~~Far more~~ Far less — the `AGC` had about **4 KB of RAM**, yet it flew nine crewed missions to the Moon.",
      "difficulty": "easy"
    },
    {
      "front": "How strong is gravity on the lunar surface compared to Earth?",
      "back": "Surface gravity scales with mass over radius squared:\n\n```\ng = GM / r^2\ng_moon = 1.62 m/s^2  (about 1/6 of Earth)\n```",
      "difficulty": "medium",
      "hint": "The Moon pulls about one-sixth as hard as Earth."
    },
    {
      "front": "What was the role of the Queqiao relay satellite in China's Chang'e 4 mission?",
      "back": "Queqiao acted as a communications relay, enabling contact between Earth and the Chang'e 4 lander and rover on the far side of the Moon — which is permanently out of direct radio contact with Earth.",
      "difficulty": "hard",
      "hint": "Think about the communication challenge posed by landing on the Moon's far side."
    },
    {
      "front": "What is the average distance from the Earth to the Moon?",
      "back": "About 384,400 km — roughly 30 Earth diameters."
    }
  ]
}
```

---
