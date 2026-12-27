Here's a README you can add to the repository as `README.md`. Copy the text below into a new file with that name.

````markdown
# WordsOfSudip

A personal English vocabulary notebook for building B1 to C2 fluency. Save words, phrases, idioms, and collocations with clear meanings and example sentences, then search, filter, and track what you have mastered.

**Live page:** `https://<your-username>.github.io/words-of-sudip/`

---

## Features

### Vocabulary notebook
- Save **words, phrases, idioms, and collocations** with a simple meaning and an example sentence.
- **Filter** by type: All, Words, Phrases, Idioms, Collocations, or ✓ Learned.
- **Search** across terms, meanings, and examples.
- **Mark entries as learned** and track progress with a progress bar.
- **Delete safely:** click ✕ once, then "sure?" to confirm.

### Today's English
- A rotating card of 14 words, phrases, idioms, and collocations at **B2, C1, and C2** levels.
- Each card shows its type, level, meaning, and an example.
- **+ Add to notebook** saves the current item; **Another one** shows the next.

### AI-assisted examples (claude.ai only)
- **Suggest B1–B2 example:** fills in a simple meaning and example when the Meaning and Example boxes are empty.
- Entries you save with blank fields are completed automatically when AI is available.
- These features run only inside claude.ai. On GitHub Pages they show a short "not available" message, and everything else still works.

### Visual experience
- **Six seasons** (Bengali *ritu*) in a 3-minute loop, with smooth colour transitions:
  - Summer: fireflies
  - Monsoon: rain
  - Autumn: falling leaves
  - Late autumn: drifting mist
  - Winter: snowfall and an icy pile
  - Spring: cherry blossom petals
- **Day and night cycle** in a 2-minute loop (90 seconds of night, 30 seconds of day), with a moving sun and moon, changing sky colours, and twinkling stars.
- **Aurora** at night, strongest in winter and late autumn.
- **Night scenes:** a rocket and a reindeer-drawn sleigh with Santa.
- **Clock:** an animated analog clock with the time in Dhaka (GMT+6).
- **Christmas touches:** a decorated tree, animated gift boxes, and fireworks.
- **New Year countdown** to 1 January.

### Accessibility and comfort
- Respects the **reduced motion** setting in your operating system. Animations stop and the page stays fully usable.
- Works on phones, tablets, and laptops, with a layout that adapts to screen size.

---

## Getting started

### Use it online
Open the GitHub Pages link above.

### Run it locally
No installation is needed.

1. Download `index.html`.
2. Open it in any modern browser (Chrome, Edge, Firefox, Safari).

Fonts load from Google Fonts when you are online. Without internet, the page uses standard system fonts.

---

## Where your data is stored

Entries are saved in your browser's local storage on the device you use. They are **not** synced between devices or browsers. Clearing your browser data removes them, so export or note important entries if you need a backup.

---

## Project structure

```
words-of-sudip/
├── index.html   # the entire app: HTML, CSS, and JavaScript in one file
└── README.md
```

The app is a single self-contained file with no build step and no external libraries.

---

## Technology

- HTML5, CSS3 (custom properties, gradients, keyframe animations)
- Vanilla JavaScript (no frameworks)
- Inline SVG for icons, snowflakes, the clock, and characters
- `localStorage` for saving entries
- Google Fonts: Fraunces and Inter

---

## Contributing

Suggestions and improvements are welcome.

1. Fork the repository.
2. Create a branch: `git checkout -b feature/your-idea`.
3. Commit your changes: `git commit -m "Describe the change"`.
4. Push the branch and open a pull request.

---

## Licence

Add your preferred licence here, for example MIT, and include a `LICENSE` file.

---

*Keep writing, keep growing.*
````
