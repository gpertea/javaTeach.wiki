## Performing a "Depth First Search" (DFS) in a graph

The main goal in a graph traversal is to "visit" all the possible vertexes that can be accessed starting from a specific vertex ("source"). The Depth First Search strategy simply involves going down every edge as far as possible from the source vertex, and backtracking whenever there are no more unvisited vertexes down such a path. 

A DFS traversal is very easy to understand when applied to a _tree_ (i.e. a graph without back-edges).

![Tree DFS](images/DFS_anim.gif)

Because a generic graph can have back-edges which can generate cycles, we need to attach a "visited" property to a vertex in order to avoid going "in circles" when following the edges.

![Graph DFS](images/DFS_anim2.gif)

The simplest and most intuitive implementation of a DFS traversal algorithm is by using __recursion__.
Here it is the pseudocode (using some naming convention loosely based on our __Graph__ java class implementation):
``` java
recursiveDFS(Vertex v) :
   v.visited = true
   for each edge e in src.adjList:
       if not e.to.visited
           recursiveDFS(e.to)
```

Notice on the animation above that there is a "stack" of vertexes (the yellow rectangles on the right) as they are "visited" in this traversal algorithm. As the recursion goes deeper, the current vertex v passed to the recursiveDFS(v) procedure is pushed onto the stack and the recursion moves on to the unvisited "neighbors" (linked vertexes) of v. When those neighbors are processed, the stack is "popped" as recursiveDFS() returns so the recursion continues with the next neighbor of the predecessor vertex and so on. When the "for each edge e" loop in the pseudocode above does not find find any unvisited neighbor for vertex v the recursion stops. 

An interesting application of the DFS algorithm could be finding a path to the exit in a maze, where each "corner" or crossroad in a maze is a vertex (and so are the start and exit locations), and a corridor connecting them is an edge in a graph representation of a maze:

![Graph DFS](images/DFS_maze.gif)

In this application the DFS should actually stop the recursion in the pseudocode above when `e.to` is the same with the exit location (vertex) - that's how the maze was "solved", when an "exit path" was found.

Keeping track of the traversal "paths" during DFS should be easy as it mirrors the recursion stack (the order in which Vertex v instances are in the call stack for `recursiveDFS(v)`.
