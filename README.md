# Maze Generator and Solver

An interactive desktop application built with **Java** and **Java Swing** that generates random mazes with guaranteed valid solution paths and visualizes how classical recursion and pathfinding algorithms explore and solve them.

## Tech Stack
- **Language:** Java
- **UI Framework:** Java Swing (with Nimbus Look & Feel)
- **Core Concepts:** Recursion, Backtracking, Graph Theory, Pathfinding & Heuristic Search Algorithms

## Features

### Maze Generation
- **Recursive Backtracker:** Uses recursive depth-first carving with backtracking to generate perfect mazes with a guaranteed valid path between start and end.
- **Recursive Division:** Recursively splits the grid with walls and openings to create structured mazes.
- **Animated Visualization:** Watch the maze being built step-by-step with adjustable animation speed, or generate it instantaneously.

### Pathfinding & Solving
- **Breadth-First Search (BFS):** Guarantees the shortest path in an unweighted grid.
- **Depth-First Search (DFS):** Uses recursion and backtracking to find a valid path.
- **Dijkstra's Algorithm:** Explores nodes by shortest accumulated distance.
- **Greedy Best-First Search:** Uses Manhattan distance heuristics to move toward the goal.
- **A\* Search:** Combines path cost and Manhattan distance heuristics for optimal pathfinding.
- **Algorithm Comparison:** Run all solving algorithms on the same maze and compare path length, cells explored, time complexity, and execution time (`ms`) in a side-by-side table.

### Interactive Controls
- Customize grid dimensions (odd rows and columns from `5` to `101`).
- Edit the maze directly using interactive modes: **Set start**, **Set end**, **Draw wall**, **Erase wall**, and **Solve manually**.
- Keyboard shortcuts: `G` (Generate), `S` (Solve), `C` (Clear path), `R` (Reset maze), `Space` (Pause/Resume).

## Project Structure
```text
├── main/           # Application entry point (main.java)
├── models/         # Grid and cell data models (Maze.java, Cell.java)
├── generation/     # Maze generation algorithms (MazeBuilder, RecursiveBacktracker, RecursiveDivision, Kruskal, prismAlgorithm)
├── pathfinding/    # Pathfinding solvers & graph utilities (BFS, DFS, Dijkstra, Greedy BFS, A*, PathfinderFactory)
├── GUI/            # Swing interface, controls, animation panel, and comparison dialog
├── sources.txt     # List of Java source files for compilation
└── run_gui.sh      # Unix/Git Bash build and launch script
```

## How to Run

### Using Command Line (Windows / PowerShell)
```powershell
mkdir out -Force
javac -encoding UTF-8 -d out @sources.txt
java -cp out main.main
```

### Using Bash (Linux / macOS / Git Bash)
```bash
./run_gui.sh
```
