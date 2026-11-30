<div align="center">

# Solving Pac-Man Game using AI Search Agents

### *Teaching Pac-Man to think before he eats.*

**Artificial Intelligence Project· Search Algorithms**

![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Tkinter](https://img.shields.io/badge/GUI-Tkinter-FFCC00?style=for-the-badge)
![AI](https://img.shields.io/badge/AI-Search%20Algorithms-8A2BE2?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-In%20Progress-orange?style=for-the-badge)

<img width="788" height="530" alt="image" src="https://github.com/user-attachments/assets/b71fdde4-e467-41f9-8ceb-738eb1bc5bfa" />


```
 %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
 %  ᗧ · · · · · · · · · ·%· · · · · · · ·%
 %%%%%%%%%%%%%%%% · %%%% · %%%%%%%%%%%% ·%
 %· · · · · · · · · · · · · · · · ·  ᗣ  ·%
 % · %%%%%%%%%% · %%%%%%%%%%%%%%%%%%%%%%%%
 %· · · · · · · · · · · · · · · · · · · ●%
 %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
```

</div>

---

##  What is this?

This is the classic **Pac-Man**, but **you don't play it, the AI does.**

Pac-Man is dropped into a maze, and before he moves a single step he **searches** through every possible route to find a path to the goal: an exit, the four corners, or every last dot on the map. As he searches, the squares he explores light up **red** on the board, so you can actually *watch* each algorithm think.

The project is based on the famous [UC Berkeley CS188 Pac-Man projects](http://ai.berkeley.edu/search.html). The original Python 2 code has been **ported to Python 3** so it runs on modern machines.

---

##  The Algorithms

| | Algorithm | Data structure | Idea | Finds shortest path? |
|:-:|---|---|---|:-:|
| 🔵 | **Depth-First Search** | `Stack` (LIFO) | Dive as deep as possible, back up when stuck | ❌ |
| 🟢 | **Breadth-First Search** | `Queue` (FIFO) | Explore in rings, closest squares first | ✅ (fewest steps) |
| 🟡 | **Uniform Cost Search** | `PriorityQueue` | Always expand the *cheapest* path so far | ✅ (lowest cost) |
| 🔴 | **A\* Search** | `PriorityQueue` | Cheapest path **+** a smart guess of what's left | ✅ (with a good heuristic) |

All four share the same skeleton. Only the **frontier** data structure changes:

```mermaid
flowchart LR
    A([Start state]) --> B[Push onto frontier]
    B --> C{Frontier empty?}
    C -- yes --> F([❌ No solution])
    C -- no --> D[Pop a node]
    D --> E{Goal?}
    E -- yes --> G([✅ Return path])
    E -- no --> H{Already visited?}
    H -- yes --> C
    H -- no --> I[Mark visited<br/>push all successors]
    I --> C
```

---

## ✅ Progress

| # | Task | File | Branch | Status |
|:-:|---|---|---|:-:|
| 0 | Port the code from Python 2 to Python 3 | *all* | `py3-port` | ✅ |
| 1 | Depth-First Search | `search.py` | `q1-dfs` | ⬜ |
| 2 | Breadth-First Search | `search.py` | `q2-bfs` | ⬜ |
| 3 | Uniform Cost Search | `search.py` | `q3-ucs` | ⬜ |
| 4 | A\* Search | `search.py` | `q4-astar` | ⬜ |
| 5 | Corners Problem | `searchAgents.py` | `q5-corners` | ⬜ |
| 6 | Corners Heuristic | `searchAgents.py` | `q6-corners-heuristic` | ⬜ |
| 7 | Eating All The Dots (Food Heuristic) | `searchAgents.py` | `q7-food-heuristic` | ⬜ |
| 8 | Closest-Dot Agent | `searchAgents.py` | `q8-closest-dot` | ⬜ |

---

##  Quick Start

**Requirements:** Python 3.11+ with Tkinter (included in the standard Windows/macOS installer). No other packages needed.

```bash
git clone https://github.com/jemimamanwana/csi344-pacman-search.git
cd csi344-pacman-search/search
```

**Play it yourself** (arrow keys or WASD):

```bash
python pacman.py
```

**Watch the AI solve a maze:**

```bash
python pacman.py -l tinyMaze   -p SearchAgent -a fn=tinyMazeSearch
python pacman.py -l mediumMaze -p SearchAgent -a fn=dfs
python pacman.py -l mediumMaze -p SearchAgent -a fn=bfs
python pacman.py -l mediumMaze -p SearchAgent -a fn=ucs
python pacman.py -l bigMaze    -p SearchAgent -a fn=astar,heuristic=manhattanHeuristic -z .5
```

**Harder challenges:**

```bash
python pacman.py -l mediumCorners -p AStarCornersAgent -z 0.5     # visit all 4 corners
python pacman.py -l trickySearch  -p AStarFoodSearchAgent         # eat every dot
python pacman.py -l bigSearch     -p ClosestDotSearchAgent -z .5  # greedy dot-muncher
```

**Run the autograder:**

```bash
python autograder.py              # all questions
python autograder.py -q q1        # one question
python autograder.py --no-graphics
```

### 🎛️ Handy flags

| Flag | What it does |
|---|---|
| `-l <layout>` | Pick a maze from `layouts/` |
| `-p <agent>` | Pick the agent that controls Pac-Man |
| `-a fn=bfs,...` | Pass options to the agent (search function, heuristic, problem) |
| `-z 0.5` | Zoom the window (handy for big mazes) |
| `--frameTime 0` | Run at full speed |
| `-q` | Quiet mode, no graphics |

---

## 🗺️ Reading a Maze

Mazes live in `search/layouts/*.lay` as plain text:

| Symbol | Meaning |
|:-:|---|
| `%` | Wall |
| `.` | Food dot (+10 points) |
| `o` | Power capsule |
| `P` | Pac-Man's start |
| `G` | Ghost |

**Scoring:** +10 per dot, +500 for clearing the board, **−1 for every step**. Shorter paths mean higher scores.

---

## 📁 Project Structure

```
lab2/
├── README.md
└── search/
    ├── search.py            ⭐ the search algorithms (DFS, BFS, UCS, A*)
    ├── searchAgents.py      ⭐ search problems, heuristics & agents
    ├── util.py              Stack, Queue, PriorityQueue + helpers
    ├── pacman.py            main entry point, runs the game
    ├── game.py              core game logic (states, grids, actions)
    ├── graphicsDisplay.py   Tkinter graphics
    ├── layouts/             all the mazes
    ├── autograder.py        local test runner
    └── test_cases/          autograder tests
```

 = the files where the actual AI is written.

---

##  Credits

- Original Pac-Man AI projects by **John DeNero, Dan Klein** and the [UC Berkeley CS188](http://ai.berkeley.edu) team, used for educational purposes.
- Assigned as Lab 2 for **CSI344 Artificial Intelligence**.
- Python 3 port and search implementations by [@jemimamanwana](https://github.com/jemimamanwana).

<div align="center">

```
ᗧ · · · · · · · · · · · · · · · · · · ·  ᗣ ᗣ ᗣ ᗣ
```

*waka waka waka* 🍒

</div>
