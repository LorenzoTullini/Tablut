# Tablut

An AI agent that plays **Tablut**, written for the University of Bologna
*Tablut Students Challenge* (2020). The agent connects to the official game
server over TCP, receives the board as JSON and replies with its move.

Tablut is an asymmetric Nordic strategy game on a 9×9 board: **White** defends
the King and tries to get it to escape to the edge, while **Black** tries to
surround and capture the King.

## Approach

- **Minimax with alpha–beta pruning** (`src/minimax`), depth- and time-limited
  so a move is always returned before the server deadline.
- **Multi-threaded search** (`SearchManager` with a pool of `Minimax` workers)
  to explore more of the tree within the time budget.
- **Heuristic with tunable weights**, evaluating features such as King safety,
  escape routes and piece balance. Separate weight sets are used for White and
  Black.
- **Weights tuned offline with a genetic algorithm** (`src/genetic`): candidate
  weight vectors play against each other and the fittest are evolved. The best
  weights are stored in [`weights.json`](weights.json).

See [`Funzionamento_Server.txt`](Funzionamento_Server.txt) for the server
protocol and [`uml.png`](uml.png) for the class design.

## Build

Java 8+. The required libraries are in [`lib/`](lib): Gson (JSON),
picocli (CLI) and JetBrains annotations. Compile `src/` with those jars on the
classpath, or open the project in IntelliJ IDEA (`Tablut.iml` is included).

## Run

Start the player against a running Tablut server:

```bash
java -cp "out:lib/*" client.Client -c white -s 127.0.0.1
```

Options (`client.Client`):

| Flag | Meaning | Default |
|------|---------|---------|
| `-c, --color` | player colour (`white` / `black`), required | — |
| `-s, --serverIp` | game server IP, required | — |
| `-t, --timer` | max seconds per move | 60 |
| `-d, --deapth` | max search depth | 5 |
| `-v, --verbose` | print more game information | off |

White connects on port 5800 and Black on port 5801 (the standard challenge
server ports).

## Training

The genetic trainer entry point is `genetic.TestTraining` (set as the jar
`Main-Class`), which evolves and evaluates the heuristic weight vectors.
