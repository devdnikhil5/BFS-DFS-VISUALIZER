# Graph Traversal Visualizer using BFS, DFS, and Greedy Best-First Search

An interactive educational graph traversal visualizer built with **Python** and **Streamlit**. This project helps learners understand how classic graph search algorithms work through step-by-step animations, queue/stack states, path reconstruction, and interactive graph rendering.

---

## Features

### Algorithms Included

* **Breadth-First Search (BFS)** with queue visualization
* **Depth-First Search (DFS)** with stack + backtracking visualization
* **Greedy Best-First Search** with:

  * Manual heuristic input
  * Auto-generated heuristics (distance to goal)
  * Demo heuristics preset
  * Priority queue / open list display
  * Step-by-step node selection explanation
  * Goal stopping condition
  * Final path reconstruction

### Visualization Features

* Highlight current node
* Highlight active traversal edge
* Mark explored edges
* Show final successful path (goal mode)
* Interactive graph rendering using **PyVis**
* **Matplotlib** fallback renderer

### Graph Input Modes

* Manual edge input (example: `A-B, A-C, B-D`)
* Sample graph loader
* Best-First Search demo graph loader
* Random graph generator

### Extra Learning Tools

* BFS vs DFS side-by-side comparison mode
* Theory tab with complexity and real-world use cases

---

## Project Structure

```text
├── app.py             # Streamlit UI and app logic
├── algorithms.py      # BFS / DFS / Best-First implementations
├── graph_utils.py     # Graph parsing, generation, rendering helpers
└── requirements.txt   # Project dependencies
```

---

## Installation

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd <your-project-folder>
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Run the Application

```bash
streamlit run app.py
```

Then open the local Streamlit URL shown in your terminal.

---

## Sample Manual Input

```text
A-B, A-C, B-D, B-E, C-F, E-G, F-H
```

---

## Best-First Search Demo Data

### Graph Edges

```text
A-B, A-C, B-D, B-E, C-F, C-G, F-H, G-I
```

### Heuristic Values

```text
A=7
B=6
C=4
D=8
E=5
F=2
G=1
H=3
I=0
```

---

## How to Test Greedy Best-First Search

1. Launch the app.
2. Select **Best-First Demo Graph** from the sidebar.
3. Choose **Greedy Best-First Search**.
4. Select:

   * **Start Node:** `A`
   * **Goal Node:** `I`
5. Choose heuristic mode:

   * **Sample Demo Heuristics**
   * **Auto by Goal Distance**
   * **Manual Input**
6. Click **Start Traversal**.
7. Observe:

   * Current selected node
   * Priority queue ordering
   * Traversed edges
   * Why each node was selected
8. Review final results:

   * Final Path
   * Total Nodes Visited
   * Path Length

---

## Notes

* Build or load a graph before starting traversal.
* Use **Single Run Mode** for one algorithm.
* Use **Comparison Mode** for BFS vs DFS.
* For Best-First Search, every node must have a heuristic value.

---

## Technologies Used

* Python
* Streamlit
* NetworkX (if used)
* PyVis
* Matplotlib

---

## Educational Purpose

This project is designed for students and beginners learning graph traversal algorithms through visual interaction.

---

## License

MIT License.

---

## GitHub Extras

### Badges

```md
![Python](https://img.shields.io/badge/Python-3.x-blue)
![Streamlit](https://img.shields.io/badge/Streamlit-App-red)
![Algorithms](https://img.shields.io/badge/Graph-Traversal-green)
![License](https://img.shields.io/badge/License-MIT-yellow)
```

### Recommended Screenshots

Add screenshots or GIFs of:

* BFS traversal animation
* DFS comparison mode
* Best-First Search priority queue
* Interactive graph visualization

### Why This Project Stands Out

* Interactive learning experience
* Clear visualization of data structures
* Multiple graph search strategies in one app
* Strong beginner-friendly educational design
* Great showcase project for GitHub portfolios
