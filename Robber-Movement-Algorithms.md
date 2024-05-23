# Hunter's Algorithm

The algorithm checks possible future positions of the robber against the potential capture areas of the cops to make each move based on both the number of paths available (area) and the furthest distance away from itself (the time it is able to remain alive by moving in direction). 

To create it, we used DFS recursion to find the adjacent paths to the robber and an internal variable, "time," to sum up the total survival times of each direction. The algorithm returns the sum of survival times of its future directions (if the next move leads to a cop "Area of Capture" or outside boundaries, the function returns its time) to select the direction with the highest survival chance and move in that direction.

