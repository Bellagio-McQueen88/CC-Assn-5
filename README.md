# ☁️ Cloud Computing Flashcards

A modern, interactive flashcard application for learning Cloud Computing concepts. Built with React and deployable to Google Cloud App Engine for free.

## Features

- 21 flashcards across 3 units (Fundamentals, Platforms, Advanced)
- Click to flip cards and reveal answers
- Navigate with arrow keys or buttons
- Jump directly to any unit
- Progress tracking
- Dynamic color themes based on current unit
- Fully responsive design
- Professional dark theme UI

## Quick Start

### Local Development

```bash
# Install dependencies
npm install

# Start development server
npm start

# Open http://localhost:3000
```

### Build for Production

```bash
# Create optimized build
npm run build
```

## Deploy to Google Cloud

See [DEPLOYMENT_GUIDE.md](DEPLOYMENT_GUIDE.md) for detailed instructions.

Quick version:
```bash
gcloud app deploy
```

## Project Structure

```
├── src/
│   ├── CloudComputingFlashcards.jsx  # Main component
│   └── index.js                       # Entry point
├── public/
│   └── index.html                     # HTML template
├── app.yaml                            # Google App Engine config
└── package.json                        # Dependencies
```

## Tech Stack

- React 18
- Vanilla CSS (no external UI libraries)
- Google Cloud App Engine

## Adding More Flashcards

Edit the `allCards` array in `CloudComputingFlashcards.jsx`:

```javascript
{
  id: 22,
  unit: "Unit 1",
  unitFull: "Cloud Computing Fundamentals",
  front: "Your question here",
  back: "Your answer here"
}
```

## License

Free to use for educational purposes.

## Author

Built with React • Deployed on Google Cloud
