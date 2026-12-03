# Position Analyzer

A free chess position analyzer powered by Stockfish. Set up any position and see the evaluation, best move, and main line.

## Setup (do this first)

The engine and chess library are not included in this zip because they are large. Add them yourself:

1. Download `chess.min.js` from https://github.com/jhlywa/chess.js/releases and put it in `www/lib/`.
2. Download the Stockfish WebAssembly build (`stockfish.js` and `stockfish.wasm`, single-threaded) from https://github.com/official-stockfish/Stockfish and put them in `www/stockfish/`.

Your folders should look like this:

```
www/
├── index.html
├── lib/chess.min.js
└── stockfish/
    ├── stockfish.js
    └── stockfish.wasm
```

## Run it

Upload the `www` folder to GitHub Pages (Settings > Pages, deploy from main) and open the link on your phone. Use "Add to Home screen" to open it like an app.

## Notes

- Free and offline once loaded. No accounts, no ads, no tracking.
- Pawn promotion automatically chooses a queen.
