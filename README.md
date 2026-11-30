*This project has been created as part of the 42 curriculum by wlu-bjor and antgarci.*

# A-Maze-ing

## Description

**A-Maze-ing** is a Python-based procedural maze generator, pathfinder, and interactive terminal visualizer developed as part of the 42 curriculum.

The project takes a configuration file defining dimensions, entry/exit coordinates, generation mode (`PERFECT=True` or `PERFECT=False`), and an optional random seed, and produces:
1. A hexadecimal-encoded output file representing the wall bitmask of every cell along with the entry, exit, and shortest path (`N`, `E`, `S`, `W`).
2. An interactive ANSI terminal interface capable of rendering the maze, animating the shortest path, toggling visibility, switching wall color themes, rotating the embedded central pattern, and exporting results to custom files.
3. A standalone, pip-installable Python package (`mazegen`) exposing the `MazeGenerator` class so the core generation and pathfinding logic can be cleanly reused in future projects.

---

## Instructions

### Prerequisites
- Python **3.10** or later
- Standard development/linting tools (if validating code quality): `flake8`, `mypy`, `build`

### Installation & Setup
Clone the repository and set up a virtual environment:

```bash
git clone <repository_url>
cd A-maze-in
python3 -m venv .venv
source .venv/bin/activate
```

If a `Makefile` is configured in your environment, you can use the standard project rules:
```bash
make install   # Install dependencies
make run       # Run a_maze_ing.py with the default config.txt
make debug     # Run with Python's pdb debugger
make clean     # Remove __pycache__ and .mypy_cache artifacts
make lint      # Run flake8 and mypy type checks
```

### Execution
Run the main program passing a valid configuration file as its sole argument:

```bash
python3 a_maze_ing.py config.txt
```

Once launched, the program generates the maze, writes the output file, plays an animated solution preview, and presents an interactive terminal menu:
1. **Re-generate a new maze** (generates a new maze with a fresh random seed)
2. **Show/Hide the shortest path** (toggles solution overlay on the grid)
3. **Animate the shortest path** (replays the step-by-step path animation)
4. **Rotate number pattern** (toggles the central closed-cell pattern between `42` and `43`)
5. **Change the wall colours** (switches between White, Blue, Purple, and Green/Bee-themed palettes)
6. **Return to original maze** (restores the initial maze generated at startup)
7. **Write result in another different output file** (exports the current maze to a custom filename)
8. **Quit**

---

## Configuration File Format

The configuration file uses a `KEY=VALUE` format (one per line). Empty lines and lines starting with `#` are ignored. Keys are case-insensitive.

### Mandatory Keys
| Key | Type | Description | Example |
| :--- | :--- | :--- | :--- |
| `WIDTH` | `int` | Number of columns in the maze (`> 0`). | `WIDTH=20` |
| `HEIGHT` | `int` | Number of rows in the maze (`> 0`). | `HEIGHT=15` |
| `ENTRY` | `x,y` | Entry coordinates within `[0, WIDTH-1]` and `[0, HEIGHT-1]`. | `ENTRY=0,0` |
| `EXIT` | `x,y` | Exit coordinates (must differ from `ENTRY` and not overlap the `42` pattern). | `EXIT=19,14` |
| `OUTPUT_FILE` | `str` | Destination path for the hexadecimal maze output. | `OUTPUT_FILE=maze.txt` |
| `PERFECT` | `bool` | `True` for a spanning-tree maze (single unique path); `False` to add loops/openings for multi-route gameplay. | `PERFECT=True` |

### Optional Keys
| Key | Type | Description | Example |
| :--- | :--- | :--- | :--- |
| `SEED` | `int` | Integer seed for deterministic, reproducible maze generation. | `SEED=42` |
| `ALGORITHM` | `str` | Generation algorithm identifier (defaults to `dfs`). | `ALGORITHM=dfs` |

### Example `config.txt`
```ini
# A-Maze-ing default configuration
WIDTH=20
HEIGHT=15
ENTRY=0,0
EXIT=19,14
OUTPUT_FILE=maze.txt
PERFECT=True
SEED=12345
```

---

## Maze Generation & Pathfinding Algorithms

### Generation Algorithm: Randomized Depth-First Search (Recursive Backtracker)
The maze grid is initialized with all four walls closed on every cell (`15` / `0xF`, represented via bitwise flags: `N=1`, `E=2`, `S=4`, `W=8`). Before carving begins, the central `"42"` pattern cells (for grids at least $9 \times 7$) are marked as blocked so they remain completely closed (`0xF`).

An iterative **Randomized Depth-First Search (DFS)** starts from `ENTRY` using a dedicated `random.Random(seed)` instance:
- At each step, unvisited valid neighbors are inspected.
- A neighbor is chosen at random, the shared wall between both cells is cleared via bitwise operations, and the neighbor is pushed onto the traversal stack.
- When `PERFECT=False`, encountering a dead-end triggers an extra wall-opening pass against adjacent free cells, creating cycles/loops so multiple routes exist between points.

### Why We Chose This Algorithm
- **Simplicity & Determinism:** Iterative DFS avoids Python recursion-depth limits on large grids while guaranteeing 100% connectivity of all non-blocked cells in $O(W \times H)$ time.
- **Natural Corridors & Pattern Preservation:** Marking the `"42"` cells as pre-blocked allows DFS to naturally carve around the emblem without breaking connectivity or requiring post-processing repairs.
- **Easy Extension to Imperfect Mazes:** Detecting backtracking points (`dead_end`) makes it straightforward to selectively open extra walls when `PERFECT=False` without creating large open areas.

### Shortest Path Solver: A* Search
To compute the shortest valid path from `ENTRY` to `EXIT`, `mazegen` implements **A\*** search using the Manhattan distance heuristic $h(x, y) = |x - x_{\text{exit}}| + |y - y_{\text{exit}}|$. This guarantees an optimal shortest path in both perfect mazes and braided/multi-path mazes.

---

## Reusable Code (`mazegen` Package)

All core maze generation and solving logic is decoupled from CLI parsing and terminal rendering inside the standalone `mazegen` package (`mazegen/generator.py`, `mazegen/algorithms.py`, `mazegen/helper.py`). It can be built into a `.whl` / `.tar.gz` distribution and installed via `pip`.

### Building & Installing the Package
```bash
python3 -m build
pip install dist/mazegen-*.whl
```

### Usage Example
```python
from mazegen import MazeGenerator

# 1. Instantiate the generator with custom parameters
maze = MazeGenerator(
    width=20,
    height=15,
    entry_pos=(0, 0),
    exit_pos=(19, 14),
    perfect=True,
    seed=42,            # Optional: omit for a random seed
    algorithm="dfs"     # Optional: defaults to "dfs"
)

# 2. Generate the maze and compute the shortest path
maze.generate()

# 3. Access the generated structure (2D list of bitmask integers: N=1, E=2, S=4, W=8)
grid: list[list[int]] = maze.get_maze()
print(f"Top-left cell bitmask: {grid[0][0]:x}")

# 4. Access the shortest solution as an ordered list of (x, y) coordinates
solution: list[tuple[int, int]] = maze.get_solution()
print(f"Path length: {len(solution)} steps -> {solution[:5]}...")
```

*(Note: `maze.generate_steps()` is also available as a Python generator yielding after each wall carving step, enabling real-time step-by-step visualization.)*

---

## Team & Project Management

### Roles & Responsibilities
- **`<login1>`**: *<Placeholder: e.g., Core `mazegen` package architecture, DFS generation algorithm, A\* solver, and packaging>*
- **`<login2>`**: *<Placeholder: e.g., Configuration parser, error handling, hexadecimal output writer, and ANSI terminal renderer/animations>*

### Tools Used
- **Version Control:** Git & GitHub/GitLab
- **Code Quality & Typing:** `flake8`, `mypy`
- **Packaging:** `setuptools` / `build`
- *<Placeholder: Add any other tools used, e.g., `pytest`, `pdb`, VS Code, etc.>*

---

## Resources & AI Usage

### References
- [Maze Generation Algorithms — Jamis Buck (The Buckblog)](https://weblog.jamisbuck.org/2011/2/7/maze-generation-algorithm-recap)
- [A* Search Algorithm — Red Blob Games](https://www.redblobgames.com/pathfinding/a-star/introduction.html)
- [Python Packaging User Guide](https://packaging.python.org/en/latest/tutorials/packaging-projects/)
- [ANSI Escape Codes Reference](https://gist.github.com/fnky/458719343aabd01cfb17a3a4f7296797)

### Use of AI
*<Placeholder: Specify which AI tools were used and for which exact tasks/parts of the project—for example:>*
- **Debugging & Edge Cases:** *<Placeholder: e.g., Used AI to review edge cases in configuration validation and coordinate bounds checking.>*
- **Documentation:** *<Placeholder: e.g., Used AI to structure the `README.md` template and verify docstring formatting against PEP 257.>*
- **Algorithm Review:** *<Placeholder: e.g., Used AI to discuss Manhattan heuristic optimization in A\* pathfinding; all code was written, tested, and verified manually by the team.>*