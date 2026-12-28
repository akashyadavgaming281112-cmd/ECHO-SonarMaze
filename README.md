# ECHO – Sonar Maze

A browser-based stealth maze game. Navigate in darkness, use sonar to reveal the maze, and avoid hunters that react to sound.

## Play

**[Play ECHO – Sonar Maze](https://YOUR-USERNAME.github.io/YOUR-REPOSITORY/)**

Replace the URL above after enabling GitHub Pages for your repository.

## Features

- Procedurally generated maze levels
- Sonar pulses that reveal walls, exits, collectibles, and enemies
- Sound-aware Hunters, deaf Stalkers, and Boss encounters
- Decoys and a silent QUIET pulse
- Collectible shards and Cores, plus hidden alarm plates
- Daily Challenge with a shared date-based maze seed
- Touch controls and keyboard support
- Sound, starting-level, left-handed, and button-size options
- Local high-score and settings storage in the browser

## Controls

### Touch
- Drag anywhere to move. A gentle drag moves quietly; a full drag runs.
- **PING** sends a sonar pulse, but alerts nearby Hunters.
- **QUIET** sends a shorter silent pulse.
- **DECOY** drops a noise-maker to lure eligible Hunters away.

### Keyboard
- **WASD / Arrow keys** — Move
- **Shift** — Sneak
- **Space** — PING
- **Q** — QUIET
- **E** — DECOY

## Run locally

No build tools or dependencies are required.

1. Download or clone this repository.
2. Open `index.html` in a modern browser.

For a local web server, run:

```bash
python -m http.server 8000
```

Then open <http://localhost:8000>.

## Publish with GitHub Pages

1. Create a new GitHub repository.
2. Upload `index.html`, `README.md`, and `.gitignore` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and `/ (root)` folder, then save.
6. Wait for GitHub Pages to publish the site. The public URL will appear in the Pages settings.

## Project structure

```text
echo-sonar-maze/
├── index.html
├── README.md
└── .gitignore
```

## Notes

- The game is a self-contained HTML/CSS/JavaScript project; it does not need a server-side backend.
- Progress and settings are stored locally in the browser using `localStorage`.
- Daily Challenge uses the device's current calendar date.
- No license is included. Add a license only if you have decided how you want others to reuse your work.
