# Café Robot: Autonomous Delivery Planning System
This project implements an intelligent planning system for **Café Robot**, an autonomous agent designed to deliver coffee to staff and TAs within a specific region of **Building H (Floor 1)**. The system focuses on navigating from the café to offices (H103) and classrooms (H-CR-104) using various search strategies.

## 🤖 Scenario Overview
The robot operates in a grid-based environment with the following workflow:

 **Initialization**: Receive orders and prepare coffee cups (max 2 at a time) in the Café Room.
 **Navigation**: Navigate through the building, interacting with automatic doors.
 **Delivery**: Reach the target destination (Staff/TA locations) and release the cups.
 **Return**: Navigate back to the start point and enter an "Idle" state.

## 🚀 Implemented Search Strategies
The project compares three fundamental AI search algorithms to determine the most efficient path for delivery:

 **Breadth-First Search (BFS)**:
 **Logic**: Explores all nodes at the current depth before moving deeper.
 **Suitability**: Ideal for a "First-Come-First-Served" (FIFO) approach to ensure fairness in order processing.

 **Depth-First Search (DFS)**:
 **Logic**: Explores as far as possible along each branch before backtracking.
 **Suitability**: Useful for "Nearest-First" delivery patterns to minimize the spread of exploration.

 **A* Search (Optimal)**:
 **Logic**: Uses heuristics to find the shortest path between the café and the destination.
 **Suitability**: Provides the most optimal solution by minimizing travel distance on the grid.


## 🛠️ System Components

 **Environment**: A modeled grid representing Building H corridors, doors, and rooms.
 **Action Set**: `Prepare Coffee`, `Move (N, S, E, W)`, `Open Door`, `Release Cups`, and `Go Idle`.
 **State Space**: Tracks robot location, cup inventory, and door status.


