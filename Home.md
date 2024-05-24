# Introduction to the Cops and Robbers Game
The game "Cops and Robbers," written in the early 1980s, is used to study and identify graph properties and the various strategies involved. The game takes place on a finite graph composed of vertices and edges. The players in the game are the cops and a robber:

Cops: They start at various vertices on the graph and move to adjacent vertices each turn.

Robber: The robber chooses its starting vertices after the cop chooses its starting vertices. The robber moves to adjacent vertices each turn, trying to evade capture by the cop.

The goal for the cops is to capture the robber by moving to the vertex the robber occupies, while the robber aims to avoid capture indefinitely.

## Increasing Robber's Speed
Usually, in the Cops and Robbers game, the cops and the robbers move at the same speed, one vertex per turn. However, we decided to create a new level of complexity and challenge, so we modified the game so that the robber's speed would move up to two vertices per turn. This change significantly affects the strategies the cops need to capture the robber successfully.

## Things to take into account
Here are the things we had to keep in account:

1. Analyzing the Graph: The graph combines multiple elements, such as vertexes and edges. Therefore, we considered this while building our game. Vertices and edges played an advantage to the cops as they could corner the robber and win the game. The graph is the fundamental way of representing the playing field and is influenced by both the cops and the robber.

2. Increased Robber Speed: The game's complexity significantly increases since the robber's speed increases to two vertices per turn. The cops must develop new strategies to anticipate and corner the robber's movements effectively.

3. Optimal Moves for Cops: To counter the robber's increased speed, the cops must find new, efficient moves. Including calculating the shortest paths, considering the robber's possible positions, and developing strategies to block or capture the robber.

## Solutions & Algorithm
To handle the increased speed of the robber and provide an optimal strategy for the cops, we developed an algorithm:
This algorithm took inspiration from the popular [Greedy Algorithm](https://en.wikipedia.org/wiki/Cop-win_graph) but is optimized to fit into the robber speed value of 2. We used how the Greedy Algorithm's repetition to find and remove any 

The algorithms used for the robber are covered in further detail here:
[Robber Movement Algorithms](https://github.com/Relaxolotl07/Cops-and-Robbers/wiki/Robber-Movement-Algorithms)

## How to Play
First, enter the grid size you want to play in. This cannot be infinite. Simply type an integer. Next, enter the number of cops you would like to be on the grid (integer). Then, choose the simulation type. For turn-based, enter the maximum number of moves. For continuous, let your code run. After, enter the coordinates for cops and the robber. You then can choose between Manual Movement, Controlling the robber, Controlling the cops, Automatic Movement, or quitting the game. 

Manual Movement: As the name sounds, it lets you control every single move in the game.

Control the robber: This lets you move the robber up, down, right, or left, depending on your choice (WASD).

Control the cops: This lets you move each cops up, down, right, or left, depending on your choice (WASD).

Automatic Movement: This automatically moves each character in the limited turns.

Quit: Exit the program.