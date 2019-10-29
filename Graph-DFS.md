## Performing a "Depth First Search" (DFS) in a graph

The main goal in a graph traversal is to "visit" all the possible vertexes that can be accessed starting from a specific vertex ("source"). The Depth First Search strategy simply involves going down every edge as far as possible from the source vertex, and backtracking whenever there are no more unvisited vertexes down such a path. 

A DFS traversal is very easy to understand when applied to a _tree_ (i.e. a graph without back-edges).

![Tree DFS](images/DFS_anim.gif)

Because a generic graph can have back-edges which can generate cycles, we need to attach a "visited" property to a vertex in order to avoid going "in circles" when following the edges.

![Graph DFS](images/DFS_anim2.gif)

The simplest and most intuitive implementation of a DFS traversal algorithm is by using __recursion__.
Here it is the pseudocode (using some naming convention loosely based on our __Graph__ java class implementation):
``` java
recursiveDFS(Vertex src) :
   src.visited = true
   for each edge e in src.adjList:
       if not e.to.visited
           recursiveDFS(e.to)
```

