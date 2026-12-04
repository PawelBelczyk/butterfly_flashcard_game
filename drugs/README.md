# Drug Memory — application

React/Vite implementation of the Drug Memory card game. This directory contains the runnable frontend application.

For project overview and repository-level instructions, see the [root README](../README.md).

## Development

Requirements: Node.js compatible with the Vite version specified in `package.json`.

```bash
npm install
npm run dev
```

## Scripts

```bash
npm run dev      # Start Vite development server
npm run build    # Create production build
npm run preview  # Preview the production build
npm run lint     # Run Oxlint
```

A `deploy` script is configured in `package.json`, but the current manifest does not declare the `gh-pages` package. Verify or add that dependency before using the deployment script.

## Application structure

- `src/App.jsx` — game state, scoring and round flow;
- `src/api/drugs.js` — retrieves medication concepts from RxNorm;
- `src/components` — header, card grid, scoreboard and game messages;
- `public/drugs` — local card images.

## Data source

Medication concept names are retrieved from the public [RxNorm API](https://rxnav.nlm.nih.gov/). The game uses a fixed list of medication search terms and associates the returned concepts with local images.

## Scope

This is a portfolio memory game. It is not a medicines database, prescribing tool or source of clinical recommendations.