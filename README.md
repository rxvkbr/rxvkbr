# Andrew Amand

I make **[Вайбкет FM](https://minvaibvet.pp.ua)** — a satirical Ukrainian radio station whose music is written live in the browser.
Роблю сатиричне українське радіо, музику якого браузер пише наживо.

I also run **[Гурток нормопсихолінгвістики](https://rxvkbr.github.io/hurtok-psycholinguistics/)** — a podcast and an open corpus of lectures on how language separates, joins and stitches the mind back together.
Веду Гурток нормопсихолінгвістики: подкаст і відкритий корпус лекцій. Цінність тут походить з патології, а не з норми.

### What I build

- **Generative music** — seven stations composed in real time by rule-based engines on the Web Audio API: weighted harmony with cadences and modulations, melodies that return, two-voice counterpoint without parallel fifths. No samples and no loops.
- **Apps without a backend** — one static site that also ships as iOS and Android apps (Capacitor, home-screen widgets, over-the-air updates through GitHub Actions) and a desktop app (Electron).
- **Sync and privacy** — device pairing with a short code, ledgers merged as a CRDT over MQTT, end-to-end encrypted (PBKDF2 → AES-256-GCM). No accounts and no tracking; anonymous daily counts only: once a day a device sends the date, platform and app version under a random id that changes every day, and a GitHub Action keeps only the totals ([live counts](https://minvaibvet.pp.ua/stats.html)).
- **Seven interface languages** — Ukrainian, English, Dutch, Polish, Arabic (right-to-left), Chinese, Russian.

### What I study

- **Norm-psycholinguistics** — a corpus built in public since 26 May 2026, when the first episode of the podcast went out. Its values rest on the declaration of pathopsycholinguistics.
- **Lectures as sites** — each lecture is a full spoken text and an interactive page; volumes are published as plain text. One static site on GitHub Pages, rendered from Markdown by a small script.
- **Cycle III** opened with «Психонейронна специфічність: назва для одного випадку». Before it: «Поріг і шов: де мова відділяє, з'єднує і зшиває».

### How I work

- Plain HTML, CSS and JavaScript; no framework, no build step.
- Everything is tested: more than 70 Playwright tests, including ones that replay hours of generated music in seconds and count the wrong notes. The count has to be zero.
- I pair-program with AI assistants: the ideas, the ear and the final word are mine; much of the typing is not.

### Where to look

- 🎛 Code: [rxvkbr/minvaibvet](https://github.com/rxvkbr/minvaibvet)
- 📻 Live: [minvaibvet.pp.ua](https://minvaibvet.pp.ua)
- 🧠 Гурток: [rxvkbr.github.io/hurtok-psycholinguistics](https://rxvkbr.github.io/hurtok-psycholinguistics/) · code [rxvkbr/hurtok-psycholinguistics](https://github.com/rxvkbr/hurtok-psycholinguistics)

Слава Україні 🇺🇦
