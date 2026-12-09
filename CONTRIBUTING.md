# Contributing to greek-trainer

Contributions are welcome — both code improvements (Vue 3, TypeScript, Vite, Vitest, Capacitor) and Greek language contributions focused on accuracy checks and audio pronunciation (see [DAILY_WORDS_AUDIO.md](DAILY_WORDS_AUDIO.md) for the word list to voice).

## Getting Started

1. Fork the repository on GitHub and clone your fork:

    ```bash
    git clone https://github.com/<your-username>/greek-trainer.git
    cd greek-trainer
    ```

2. Install dependencies:

    ```bash
    npm install
    ```

3. Start the development server:

    ```bash
    npm run dev
    ```

## Making Changes

-   Create a focused branch from `main` (for example, `fix/greek-spelling-check` or `feat/daily-words-audio`).
-   Keep pull requests scoped to a single task or topic.
-   Follow existing TypeScript strictness and composable architecture patterns.
-   For Greek language contributions, focus on accuracy verification and audio recordings/pronunciation assets, referencing [DAILY_WORDS_AUDIO.md](DAILY_WORDS_AUDIO.md) when adding voice lines.

## Checks Before Opening a Pull Request

Run type-checking and unit tests locally before submitting:

```bash
npm run type-check
npm run test:run
```

If your changes affect the production bundle or Capacitor Android sync, also run:

```bash
npm run build
npm run capacitor:sync
```

## Reporting Bugs & Suggesting Content

-   Open an issue and describe the steps to reproduce, expected behavior, and actual behavior (plus browser, OS, or Android version if relevant).
