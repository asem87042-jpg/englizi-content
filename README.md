# Englizi Content

The live content backend for **5 Englizi**, an English graded-reader Android app for Arabic-speaking learners. The app reads this repository directly: anything published here appears in the app on its next content sync — no app update required.

**51 published articles · graded A1–B2 · narrated audio with word-by-word highlighting · vocabulary and a comprehension quiz in every article**

## What learners get

Every article is a complete mini-lesson:

- **Graded text** written for a specific level (A1, A2, B1 or B2)
- **Narrated audio** with a timing for every single word (milliseconds), so the app can highlight words karaoke-style while listening
- **Vocabulary glosses** for the article's key words
- **A short comprehension quiz** at the end

## Series

| Series | What it is |
| --- | --- |
| Phrasal Verbs | Short graded stories built around everyday phrasal verbs |
| What's Up America | American everyday English and culture, graded |
| Deep Dive | Longer advanced reads on real-world topics — news, business, marketing, AI |
| German Practice | A German corner inside the English app: A1 speaking drills with audio and quizzes |

## Repository layout

| Path | Contents |
| --- | --- |
| `manifest.json` | The index the app downloads first: version, publish dates, the article list, series definitions, and retracted items. |
| `articles/<id>.json` | One article package per file: sentences with per-word timings, vocabulary, and the quiz. |
| `audio/<id>.mp3` | The narration for the article with the same id. Audio and timings are one unit — never publish one without the other. |
| `covers/`, `images/` | Cover art and in-article images. |

## Publishing rules

A new article is exactly three things, committed together:

1. `articles/<id>.json`
2. `audio/<id>.mp3` with the same id
3. A new entry in `manifest.json` — and a bump of its `version`

## License

Content in this repository is licensed under the [Creative Commons Attribution 4.0 International License](LICENSE) (CC BY 4.0) — you may reuse it with attribution.

---

Maintained by [Asem Elfqy](https://github.com/asem87042-jpg) — independent Android developer building language-learning tools for Arabic speakers.
