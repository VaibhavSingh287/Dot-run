DOT://RUN

A pixel-dot-matrix arcade game inspired by Nothing's design language. Navigate the grid, remember the sequence, and survive the maze.

platform Web language Vanilla JS audio Web Audio API MIT

What is DOT://RUN?

DOT://RUN is a minimalist browser arcade game built on a dot-matrix grid. No installs, no frameworks, no fuss — just a single HTML file and your reflexes.

🎯 Sequence memory — A color order flashes briefly. Collect dots in that exact order or lose a life
🚧 Obstacle survival — Static blockers early on, moving ones from level 5 onward
⚡ Progressive difficulty — Grid grows, timer accelerates, decoy dots appear at level 8
🔊 Procedural audio — All sound effects synthesized via Web Audio API, zero audio files
💾 Persistent stats — High score and last level saved between sessions
Getting Started
Prerequisites
Any modern browser
Node.js (optional, for the Vite dev server)
Setup
Clone the repository
bash
git clone https://github.com/VaibhavSingh287/Dot-run.git
Install dependencies (optional)
bash
npm install
Run locally
bash
npm run dev

Then open http://localhost:3000

Or just open index.html directly in your browser — no server needed at all.

⚠️ Never commit .env to version control (it's already in .gitignore)
How It Works
Watch the sequence — A color order flashes on screen at the start of each level
Navigate the grid — Use keyboard or the on-screen D-pad to move your dot
Collect in order — Hit the matching colored dots in the exact sequence shown
Avoid obstacles — White blockers kill on contact; moving ones appear from level 5
Beat the clock — The timer drains constantly; it drains faster as levels increase
Survive decoys — From level 8, extra dots appear to mislead you
Controls
Action	Keyboard	Mobile
Move	W A S D / Arrow keys	On-screen D-pad
Pause	P	Centre button
Restart level	R	—
Start / Retry	Enter / R	Tap button
Tech Stack
Language: HTML, CSS, JavaScript
UI: Vanilla DOM — no framework
Audio: Web Audio API (procedural synthesis)
Persistence: LocalStorage
Dev Server: Vite (optional)
Font: Share Tech Mono via Google Fonts
Project Structure
dot-run/
├── index.html       # The entire game — HTML + CSS + JS
├── package.json     # Vite dev server config (optional)
├── .env.example     # Environment variable reference
└── metadata.json    # App metadata
Difficulty Curve
Level	Grid	Sequence Length	Moving Obstacles	Decoys
1	10×10	3	✗	✗
5	14×14	5	✓	✗
8	18×18	7	✓	✓
10+	20×20+	8+	Faster	More
Security
Store any API keys in a .env file — never commit them
The .env.example file is safe to commit — it contains no real secrets
Review package.json to ensure no sensitive values are hardcoded
Contributing

Contributions welcome! Open an issue or submit a PR — the whole game lives in index.html, keep it that way.

Support
🐛 Report a bug
💡 Request a feature
📚 Web Audio API docs | Vite docs
