# Enink

**Learn to read Japanese on your phone, or on a Kindle.**

Enink is a light web app that teaches you to read hiragana, katakana and the 2,136 jōyō kanji (the official list of kanji in common use). It has its own spaced repetition, it grades your handwriting stroke by stroke, and it runs in the Kindle's e-ink browser. No account, no server, no framework. Just vanilla JavaScript.

The name mixes *e-ink* and *nihon* (日本).

**Try it:** [enink.vercel.app](https://enink.vercel.app)

> **About this repository.** Enink's source code is private. This repo tells the story of the project and documents how it works. If you use the app and want something added or fixed, [open an Issue](../../issues). Bug reports and feature requests are both welcome.

> **Language.** The app's interface and explanations are in Brazilian Portuguese. It was built for Brazilian learners.

---

## Screenshots

| | |
|---|---|
| ![Welcome screen](docs/screenshots/home.png) | ![Dashboard: progress toward reading a newspaper and literature](docs/screenshots/dashboard.png) |
| Home: the 12-stage path and a quick review | Kana lesson: learn one, get asked right away |
| ![Kana lesson: one item at a time](docs/screenshots/lesson.png) | ![Writing practice, stroke by stroke](docs/screenshots/stroke-practice.png) |
| Kanji card: keywords, on and kun readings, real words | Writing practice: every stroke gets a score |
| ![Reading a classic with furigana only on new kanji](docs/screenshots/reading.png) | ![The learning trail, stage by stage](docs/screenshots/trail.png) |
| Review: a short block, never a pile | The same app on a Kindle e-ink screen |

---

## What it does

- **A 12-stage path.** Hiragana, katakana, kanji from 1st to 6th grade, then the remaining 1,110 kanji in four stages.
- **Lessons built to stick.** One item at a time, quizzed on the spot. Then everything mixed, with two correct answers in a row required for anything you missed. At the end, you write each one from memory.
- **Spaced repetition without the backlog.** Leitner boxes at 1, 2, 4, 8, 16, 32, 64 and 128 days. You never see "31 cards due". You get a short block with a bit of everything.
- **Handwriting with real stroke order.** You write freely, in your own hand. Each stroke is scored 0 to 100 for shape, direction and position. A stroke passes at 70.
- **Characters drawn from strokes, not fonts.** Cards and questions draw each character with the same strokes you practice. Print fonts join strokes and add serifs, which confuses beginners. The printed form shows up small, next to it.
- **On the street.** Real signs and useful phrases that unlock as you learn the kanji in them.
- **Tests.** A placement test, a short test per stage and a final exam.
- **Readings.** Texts with furigana and a tap-to-see glossary.
- **Your own texts.** Paste anything, like a news article or song lyrics, and see how much of it you can already read. It stays on your device.
- **Offline and private.** Progress lives on the device, with export and import. A service worker keeps the app and its data available without a connection.

---

## Why I built it

I wanted to read Japanese. Not speak it first, not pass a test first. Read it.

The goal is also the final exam: read the opening of Natsume Sōseki's *I Am a Cat* (『吾輩は猫である』) without help, and read a news article from 2026. The article in the app is an original text, written from official Japanese government sources on the 2025 census.

Two things pushed me to build instead of use an existing app.

First, most SRS apps punish you for skipping a day. The pile of due cards grows, and the pile becomes the reason you stop. I wanted review to feel like a short warm-up, every day, no matter how long I'd been away.

Second, I read on a Kindle. An e-ink screen is calm and great for long sessions. Almost no learning app works in its browser. So the Kindle became a hard requirement, not a nice-to-have.

---

## How it's built

### Vanilla JS, zero runtime dependencies

The app is static HTML, CSS and native ES modules. There is no build step. The site folder is what gets deployed. The only dev dependency is a JavaScript parser used by the compatibility linter.

Why: the Kindle browser is old, and every framework or bundler adds code I'd have to verify against it. Without dependencies, I know exactly what runs on the device. It also keeps the app small and fast on slow hardware.

### Designing for e-ink and the Kindle

The Kindle browser is a Chromium 75. That sets the floor for everything:

- **ES2018 only.** No optional chaining, no nullish coalescing, no dynamic import, no `Intl`.
- **Old CSS.** No `gap` in flexbox, no `clamp()`.
- **A linter that enforces it.** A custom check parses every script as ES2018 and blocks a list of APIs and CSS features that arrived after Chromium 75. It also makes sure the pure logic layer never touches the DOM.
- **An e-ink mode.** The app detects the Kindle and switches to pure black on white, with no reliance on color. You can also force it on or off in settings.
- **Real screen height.** Small screens like the 6" Kindle get tighter spacing, measured from the actual viewport instead of `100vh`.
- **A device probe page.** A diagnostic page shows what the current browser can and cannot do. Useful when testing on a new Kindle.
- **HTTP only.** The Kindle won't open local files, so development serves the app over the local network.

The visual style is sumi-e ink painting: dry brush strokes, an ensō, a mountain. All of it is drawn by deterministic code as SVG. The same seed always draws the same stroke, so it looks hand-made but renders the same on every device.

### The SRS design

Each learned item sits in a Leitner box. Getting it right moves it up. Missing it sends it back.

The daily block is where Enink differs. Items are split into three groups by how solid they are:

- **A, solid:** boxes 6 to 8
- **B, medium:** boxes 3 to 5
- **C, weak:** boxes 1 and 2, the things you just learned or just missed

Every block has some of each. The focus rotates day by day: C, B, C, A. The group in focus gets half the slots, the next gets 30%, the last gets 20%. So weak items show up all the time, and solid ones never vanish for weeks.

Inside a group, overdue items come first, then whatever you saw longest ago. Each card shows once per block. Forgotten cards come back the next day, and you can reinforce them right away.

Every lesson starts with a 6-card warm-up picked this way. The home screen has a 10-card quick review. Once you reach 2nd-grade kanji, kana shows up less: never more than a quarter of the block, and solid kana only returns when it's due.

### Stroke correction

Stroke data comes from KanjiVG, in the official order. A build script converts each stroke into a compact polyline and stores it as short text, a couple of characters per point.

When you write, the app compares the **shape** of your stroke with the model. It does not ask you to trace on top. It tolerates offset and size, then checks three things: shape, direction, and position relative to the strokes you already wrote. Loops, where direction doesn't matter, are handled separately. So are tiny dots, which only need to land in the right place.

If you miss while writing from memory, help comes in steps: first the starting point, then the stroke. On the third miss, the correct stroke is placed and you keep going. At the end, the model is drawn over your writing so you can compare.

What it does not do: judge calligraphy. Brush pressure and style are out of scope. It checks overall shape, order and direction.

### The content pipeline

Content lives in source files and is compiled into the JSON the app loads. A set of Node scripts, with no production dependencies, does the work:

1. **Download.** Fetch the dictionaries and datasets into a local cache, about 16 MB, outside git. Every source is pinned with its URL, size and SHA-256 in a lock file.
2. **Order the path.** Build the order of the 2,136 kanji by stage, using newspaper and literature frequency. The order is then frozen, because saved progress depends on it. The script refuses to overwrite it unless forced, and can recheck it without writing.
3. **Build packages.** Generate dictionary data for each batch of 100 kanji.
4. **Write the Portuguese.** For each batch, a writer picks readings and example words **by index** from the package and writes only the Portuguese keywords. No Japanese is typed by hand. A written guide sets the rules: 1 to 3 keywords, each kanji with a unique first keyword, every reading used in an example word must be listed.
5. **Back-translate blind.** A reviewer translates the Portuguese keywords back to English without seeing the kanji or the original English. A script flags every kanji whose back-translation doesn't match the dictionary. Those get a second, open review.
6. **Fill readings.** Add on and kun readings when common dictionary words use them, and mark "none in common use" when none do.
7. **Validate and compile.** Check kana, signs, kanji, readings and the exam, then compile everything for the site.

All 22 kanji batches were written and back-translated this way.

### Testing

One command runs three checks in order:

- **Unit tests** with Node's built-in test runner, on the pure logic: spaced repetition, the daily block, the path, lesson flow, questions, furigana, stroke scoring, the brush and pasted texts.
- **Compatibility lint** against the Kindle's Chromium 75.
- **Content validation** for everything in the content folder.

The code is split so this works. The core logic has no DOM at all, which makes it easy to test in Node. Storage, data loading, voice and offline sit in a platform layer. UI pieces and screens sit on top.

---

## Design decisions and trade-offs

- **Reading first.** Enink teaches you to recognize and read. It doesn't teach speaking or grammar in depth. That keeps it focused, and it means it won't be your only resource.
- **No account, no server.** Your progress is yours and stays on your device. The cost: no sync between devices. Export and import cover that for now.
- **A frozen kanji order.** It protects saved progress. The cost: improving the order later means migrating everyone's data.
- **Old browser as the floor.** Targeting Chromium 75 rules out a lot of modern JS and CSS. In return, the app runs on hardware people already own.
- **Stroke scoring, not calligraphy.** Free writing with a tolerant score is friendlier than strict tracing. The cost: it won't tell you your strokes look clumsy, only that they're wrong.
- **Lyrics are never shipped.** A music feature exists: official videos play in the app, with a listening lesson built from loose words. The lyrics themselves are never distributed. A script checks the lesson words against the published lyrics in memory only. The feature is switched off for now.

---

## Roadmap

There's no public roadmap yet. What I know so far:

- The music lessons are built for 23 songs but disabled. Bringing them back is on the list.

Want something else? [Open an Issue](../../issues). Requests from real use shape what comes next.

---

## Request a feature or report a bug

Use [Issues](../../issues) on this repo.

**For a bug,** please include:

- What you did, what you expected, and what happened
- Your device and browser (for a Kindle, the model and year)
- The stage or screen where it happened
- A screenshot, if you can

**For a feature,** tell me what you're trying to do and why. The problem matters more than the solution.

Please don't paste exported progress files or personal data into Issues.

---

## Data sources and credits

Enink is built on the work of others. The data comes from these sources, under their licenses:

- **JMdict, KANJIDIC and KRADFILE** by the [Electronic Dictionary Research and Development Group](https://www.edrdg.org/), CC BY-SA 4.0.
- **[KanjiVG](https://kanjivg.tagaini.net/)** (stroke order and shapes) © Ulrich Apel, CC BY-SA 3.0.
- **[kanji-frequency](https://github.com/scriptin/kanji-frequency)** (newspaper and literature frequency) by Dmitry Shpika, CC BY 4.0.
- **[Aozora Bunko](https://www.aozora.gr.jp/)** literary texts, in the public domain.

The app's dictionary, stroke and kanji data derive from these sources and are shared under the same share-alike terms. Full credits appear inside the app, in Settings → About and credits.

---

## License

The Enink app and its source code are © Henrique Martins. All rights reserved. This is not an open source project.

This repository contains documentation only. Third-party data used by the app keeps its own license, listed above.

---

Built by [Henrique Martins](https://github.com/ohenrydev), Tech Lead and Platform Engineer in Curitiba, Brazil.
