# AI Pathfinder Visualizer

This is an interactive Python-based GUI application designed to visualize various Artificial Intelligence pathfinding and graph search algorithms. Built using the tkinter library, the application allows users to observe in real-time how different algorithms navigate a 2D grid from a Start point to a Target point.

## Key Features

* Real-Time Animation: Step-by-step visualization of the search process with a visual delay of 0.05s.
* 6 Classical Search Algorithms: Includes Breadth-First Search (BFS), Depth-First Search (DFS), Uniform Cost Search (UCS), Depth-Limited Search (DLS), Iterative Deepening DFS (IDDFS), and Bidirectional Search.
* Interactive Controls: Dropdown menu for algorithm selection and a reset button to clear the grid.
* Color-Coded Feedback: Distinct colors represent visited nodes, frontier nodes, and the final path for clear analysis.

## Installation and Dependencies

This project requires Python 3.x to run. While it primarily uses Python's built-in libraries, you should ensure your environment is set up correctly.

### 1. Prerequisites
Ensure you have Python installed. You can check this by running `python --version` in your terminal.

### 2. Installing Dependencies
The project uses the following standard libraries:
* tkinter (GUI)
* collections (Deque for BFS)
* heapq (Priority Queue for UCS)
* time (Delays for visualization)

If you plan to extend this project using external libraries like Pygame, you can install them using:
`pip install pygame`

Note for Linux Users: If tkinter is not installed by default, use:
`sudo apt-get install python3-tk`

## How to Run the Code

Follow these steps to run the application locally:

1. Download or Clone the Repository: Save the project files to your local machine.
2. Open Terminal/Command Prompt: Navigate to the directory containing the file (e.g., AI.ipynb or AI.py).
3. Execute the Script: Run the following command:
   `python AI.py`
   (Note: If you are using a Jupyter Notebook, simply run the cell containing the main() function).

## Visual Legend

* Orange (S): Start Position (5, 7)
* Red (T): Target Position (6, 1)
* Black: Walls / Obstacles (Non-traversable)
* White: Empty / Unexplored Nodes
* Purple: Frontier Nodes (Nodes currently in the queue/stack)
* Light Blue: Visited Nodes (Nodes already explored)
* Green: Final Path (The resulting path from Start to Target)
