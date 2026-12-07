# Rock Paper Scissors

A browser-based Rock Paper Scissors game built with HTML, CSS, and vanilla JavaScript. Play against a randomly choosing computer opponent; the first side to reach five points wins the match.

## Features

- Rock, Paper, or Scissors choices
- Random computer choice each round
- Round result shown after each choice
- Separate player and computer scores
- Match winner announced when either side reaches five points
- Responsive button and score layout

## How to play

1. Start the page in a browser.
2. Choose **Rock**, **Paper**, or **Scissor**.
3. The computer selects a move at random. A tie gives no points; otherwise the winner earns one point.
4. The first to five points wins. Start choosing again to play another match.

## Run locally

No dependencies or build step are needed. Clone the project and run a local static server from its directory.

### Windows (PowerShell)

```powershell
git clone https://github.com/chaitanya-kondemsetti/Rock-Paper-Scissor.git
cd Rock-Paper-Scissor
py -m http.server 8000
```

Open <http://localhost:8000>. If `py` is unavailable, install Python 3 and use `python -m http.server 8000`. You may also open `index.html` directly.

### macOS (Terminal)

```bash
git clone https://github.com/chaitanya-kondemsetti/Rock-Paper-Scissor.git
cd Rock-Paper-Scissor
python3 -m http.server 8000
```

Open <http://localhost:8000>. Stop the server with `Ctrl+C`.

## Project files

```text
Rock-Paper-Scissor/
├── index.html              # Game controls and score display
├── Rock-Paper-Scissor.css  # Game layout and responsive styles
├── Rock-Paper-Scissor.js   # Round logic, random choice, and scoring
└── LICENSE                 # MIT License
```

## Tech stack

- HTML5
- CSS3
- JavaScript (no libraries or frameworks)

## License

This project is distributed under the MIT License. See [LICENSE](LICENSE) for details.
