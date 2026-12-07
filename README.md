# Andrew Amand

I make **[Вайбкет FM](https://minvaibvet.pp.ua)** — a satirical Ukrainian radio station whose music is written live in the browser.
Роблю сатиричне українське радіо, музику якого браузер пише наживо.

### What I build

- **Generative music** — seven stations composed in real time by rule-based engines on the Web Audio API: weighted harmony with cadences and modulations, melodies that return, two-voice counterpoint without parallel fifths. No samples and no loops.
- **Apps without a backend** — one static site that also ships as iOS and Android apps (Capacitor, home-screen widgets, over-the-air updates through GitHub Actions) and a desktop app (Electron).
- **Sync and privacy** — device pairing with a short code, ledgers merged as a CRDT over MQTT, end-to-end encrypted (PBKDF2 → AES-256-GCM). No accounts, no analytics.
- **Seven interface languages** — Ukrainian, English, Dutch, Polish, Arabic (right-to-left), Chinese, Russian.

### How I work

- Plain HTML, CSS and JavaScript; no framework, no build step.
- Everything is tested: more than 70 Playwright tests, including ones that replay hours of generated music in seconds and count the wrong notes. The count has to be zero.
- I pair-program with AI assistants: the ideas, the ear and the final word are mine; much of the typing is not.

### Where to look

- 🎛 Code: [rxvkbr/minvaibvet](https://github.com/rxvkbr/minvaibvet)
- 📻 Live: [minvaibvet.pp.ua](https://minvaibvet.pp.ua)

Слава Україні 🇺🇦
