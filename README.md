# Drug Memory — gra pamięciowa

A browser-based memory game built with React. The player is shown a set of medication cards and must select each one only once. After every correct selection, the cards are shuffled; selecting a previously chosen card ends the round. The goal is to remember all 12 items.

The application source is located in the `drugs/` directory.

## Features

- Medication cards retrieved from the RxNorm API;
- Randomized card order after each successful selection;
- Current score and best score tracking during the session;
- Win and game-over states;
- Loading and error states for API requests;
- Local medication image assets.

## Tech stack

- React 19;
- JavaScript (ES modules);
- Vite 8;
- Fetch API;
- Oxlint;
- RxNorm API for medication concept data.

## Run locally

```bash
git clone https://github.com/PawelBelczyk/butterfly_flashcard_game.git
cd butterfly_flashcard_game/drugs
npm install
npm run dev
```

Vite prints the local development URL in the terminal.

## Available scripts

Run these commands from the `drugs/` directory:

```bash
npm run dev      # Start development server
npm run build    # Create production build
npm run preview  # Preview production build
npm run lint     # Run Oxlint
```

A `deploy` script is present in the application manifest. Before using it, verify that the `gh-pages` package is installed: the current package manifest does not declare it as a dependency.

## How the game works

The application requests medication concepts from RxNorm, maps the returned data to local card assets and shuffles the cards. The score increases when a new card is selected. Selecting a card already chosen in the current round ends the game; finding all 12 cards completes it.

## Educational scope

This project is a memory game, not a medicines reference or clinical decision-support tool. Medication names are retrieved from RxNorm for the game experience. The app does not provide dosing, treatment recommendations or patient-specific medical advice.

## Author

Paweł Belczyk — [GitHub](https://github.com/PawelBelczyk).