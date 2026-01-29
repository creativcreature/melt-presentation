# MELT AI Strategy Presentation

A polished reveal.js slide deck for MELT Atlanta's AI strategy presentation.

## Quick Start

```bash
# Navigate to the presentation folder
cd /Users/x/clawd/melt-presentation

# Start a local server
npx serve .

# Or with Python
python3 -m http.server 8000

# Or with PHP
php -S localhost:8000
```

Then open `http://localhost:8000` in your browser.

## Navigation

- **Arrow keys** — Navigate between slides
- **Space** — Next slide/fragment
- **Escape** — Overview mode
- **S** — Speaker notes (if added)
- **F** — Fullscreen
- **B** — Pause/blackout

## Structure

```
melt-presentation/
├── index.html    # Main presentation
├── style.css     # Custom MELT styling
└── README.md     # This file
```

## Features

- Dark, minimal aesthetic matching MELT V2 website
- Fade transitions for sophisticated feel
- Auto-animate for smooth element transitions
- Fragment animations for progressive reveals
- Fully responsive
- Arrow key / click navigation
- Locked viewport (no scrolling)

## Deployment

Ready to deploy to any static hosting:
- Netlify: Drag and drop the folder
- Vercel: `vercel deploy`
- GitHub Pages: Push to a `gh-pages` branch

## Content Sources

Built from `/Users/x/clawd/melt/`:
- CEO Transcript
- AI Toolkit Research
- Demo Pitches
- Brand Synthesis
