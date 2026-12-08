# I-And-AI

AI-assisted mini-project workspace focused on educational games and lightweight web apps, deployed via GitHub Pages.

**Live site:** https://ngnnah.github.io/I-And-AI/

## What this repo contains

This repository is split between:

- `projects/`: source-first development copies
- `public/`: GitHub Pages deployment artifact (served as-is by Actions)

The current portfolio includes:

### Educational Games

- **Pokemon Math World** (`projects/pokemon-math-world`)  
  Multi-level math game for elementary learners (addition, subtraction, multiplication, division, word problems). 40+ Pokemon, 3 difficulty levels, local progress saving.
- **Iron Academy** (`projects/iron-academy`)  
  Story-driven Grade 5-6 math game with Feynman-style explanations, SAT vocabulary builder, and 3 attempts per question with hints.

### Multiplayer Games

- **Harmonies** (`projects/gaming/harmonies`)  
  Turn-based spatial puzzle board game. Build landscapes with stacked tokens on hex grids, create animal habitats, and score points through strategic placement.
- **Ito** (`projects/gaming/ito`)  
  Cooperative number guessing game. Players describe secret numbers using themes without revealing values. Great for family game night over video call.
- **Momo Seek** (https://ngnnah.github.io/momo-seek/, code at https://github.com/ngnnah/momo-seek)  
  Hidden-object game: find one thing in a crowd on Codex-drawn Osaka scenes. Same board number, same board on every phone, for playing over a call.
- **Nanja Monja** (`projects/gaming/nanja-monja`)  
  Real-time multiplayer memory card game where players create funny names for quirky creatures.
- **Codenames** (`projects/gaming/codenames`)  
  The classic team word-guessing game with spymasters and operatives.

### Productivity Tools

- **GitHub TODO App** (`projects/github-todo-app`)  
  Static TODO app that stores tasks in a user-owned GitHub repo through the Contents API. Zero backend required.
- **Live desk** (`projects/live-desk`)  
  Claude Code workflow: each session keeps one markdown file with a Status block and a log of every reply, answered inline in MarkText.
- **own-shelf** (https://ngnnah.github.io/own-shelf/, code at https://github.com/ngnnah/own-shelf)  
  Reading app: a bookshelf of PDFs, articles, web links and Kindle notes, with highlights, notes and export. Syncs through Firebase, or stays on one device.
- **PR Spotlight** (`public/projects/pr-spotlight`)  
  Picture-book deck: every merged PR gets a picture of the people behind it and a lesson from its diff. Code: https://github.com/ngnnah/pr-spotlight

## Repository layout

```text
.
├── .github/workflows/deploy.yml    # Deploys GitHub Pages from ./public on push to main
├── CLAUDE.md                       # Workspace guidance for AI-assisted development
├── projects/                       # Source projects (edit here first)
│   ├── pokemon-math-world/
│   ├── iron-academy/
│   ├── github-todo-app/
│   └── gaming/
│       ├── harmonies/
│       ├── ito/
│       ├── nanja-monja/
│       └── codenames/
├── public/                         # Published site root for GitHub Pages
│   ├── index.html                  # Landing page linking to projects
│   └── projects/
├── resources/screenshots/          # Documentation screenshots
└── tools/                          # Small Python helpers (date/pdf utilities)
```

## Development workflow

1. Implement changes in `projects/<app>/`.
2. Validate locally (open directly or run a local static server).
3. Sync deployable files into `public/projects/<app>/`.
4. Update `public/index.html` when adding/removing a project.
5. Commit + push to `main` (GitHub Actions deploys automatically).

### Sync example

```bash
rsync -av --delete --exclude='.git' --exclude='node_modules' \
  projects/gaming/codenames/ public/projects/gaming/codenames/
```

## Local run and tests

### Python tooling (root)

This repo uses `uv` (see `pyproject.toml`):

```bash
uv sync
uv run python tools/datetime_util.py
uv run python tools/pdf_util.py --help
```

### GitHub TODO App

```bash
cd projects/github-todo-app
npm install
npm start
npm test
npm run test:e2e
```

### Nanja Monja

```bash
cd projects/gaming/nanja-monja
npm test
npm run test:watch
```

### Codenames

```bash
cd projects/gaming/codenames
npm test
```

### Ito

```bash
cd projects/gaming/ito
npm install
npm test
npm run test:watch
npm run test:coverage
```

### Harmonies

```bash
cd projects/gaming/harmonies
python3 -m http.server 8080
# Open http://localhost:8080
npm test  # Run unit tests
```

## Deployment

- Workflow file: `.github/workflows/deploy.yml`
- Trigger: push to `main` (or manual dispatch)
- Publish source: `./public`
- URL: https://ngnnah.github.io/I-And-AI/

## Important repo conventions

- Keep source and deployed copies in sync (`projects/` and `public/projects/`).
- `data/` is ignored globally in `.gitignore`; if a project uses `js/data/`, add those files with `git add -f` when needed.
- Avoid committing secrets/tokens; e.g. the TODO app should use fine-grained GitHub PATs scoped to one repository.

## Ongoing development priorities

- Keep each project README current when behavior or setup changes.
- Add test coverage when changing game logic in multiplayer apps.
- Prefer small, isolated changes and keep deploy sync steps explicit in commits.
