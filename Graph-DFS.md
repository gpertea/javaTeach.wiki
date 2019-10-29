## Performing a "Depth First Search" (DFS) in a graph

The main goal in a graph traversal is to "visit" all the possible vertexes that can be accessed starting from a specific vertex ("source"). The Depth First Search strategy simply involves going down every edge as far as possible from the source vertex, and backtracking whenever there are no more unvisited vertexes down such a path. Because a graph can have cycles, we need to attach a "visited" property to a vertex in order to avoid going "in circles".

