


## There is classes provided to us for exercise, private methods built based on famous algorithms and helping classes to help.
For private methods based on famous algorithms please visit WIKI relevant page: https://github.com/kuty007/Ex3-OOP.wiki.git

 ## Node Data:
 
Represents vertex of Directed Weighted Graph - construct of key and location. 

https://en.wikipedia.org/wiki/Vertex_(graph_theory)

 ## Directed Weighted Graph:
 ![Graph_cycle](https://user-images.githubusercontent.com/80645472/147454359-0387ac0e-709d-42ec-a23a-cf439a53f1a3.gif)
 
Each DiGraph contain dictionary of his nodes, and each node contain his edges.
In addition each DiGraph holds the number of edges in the graph and a mode counter 
that represent the number of changes in the graph. 

https://en.wikipedia.org/wiki/Directed_graph


 # Directed Weighted Graph Algorithms:
 ***Represents algorithms that can be used on directed graph:***

 ### is Connected - Checking if there is a valid path from each node to others.
 https://en.wikipedia.org/wiki/Connectivity_(graph_theory)

 - **Method** - Using a ***isConnected_bfs*** and ***Transpose*** functions.
 
 
  ### Shortest Path - Presents the shortest path between source to destination. 
  - **Method** - Checks the shortest route using a Dijkstra function.
  - Checking for extreme cases - same node added twice, the node does not exist in the graph.
 
 https://en.wikipedia.org/wiki/Shortest_path_problem
 
 ![spsa](https://user-images.githubusercontent.com/80645472/147453694-41aaa2d4-bbec-4009-81f2-0dafbf440a5e.gif)
 
 
 ### Center - Finds the vertex which minimizes the max distance to all the other nodes
 - **Method** - Checks the shortest path between a vertex and the rest of the vertices, compares the lengths of the orbits and selects the longest one. Do this for each vertex and finally compare the maximum of all and take the lowest.
 *Checking for extreme cases* - if the graph not connected we can't find a center.
 
 
 https://en.wikipedia.org/wiki/Graph_center
 
  ### TSP - Travelling salesman problem - Computes a list of consecutive nodes wich go over all the nodes in cities.
  https://en.wikipedia.org/wiki/Travelling_salesman_problem
- **Method**
 - Checking for extreme cases - 



 ![Sa_poland_tsp](https://user-images.githubusercontent.com/80645472/147453871-36d85b77-5dd2-44d3-8109-51fe13cf781a.gif)
 


