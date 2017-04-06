The [GridWalker](https://github.com/jonasberlinma/AI-Pacman/blob/master/src/main/java/edu/ucsb/cs56/projects/games/pacman/GridWalker.java) gives you access to a number of useful ways of navigating the grid. A Point is a point on the board p(x,y), where x is the horizontal axis and y the vertical. Like in graphics systems the origin (0,0) is in the upper left corner and it is zero based. Pacman and ghost can be located at points and only step to a neighboring point. Some of the useful parts of the GridWalker:

`public void printGraph(String fileName)`

used to write the board as a graph. Edges and nodes are written to separate files in a format that can be directly loaded into [Gephi](https://gephi.org/).

`public Path getShortestPath(int fromX, int fromY, int toX, int toY)`

returns a Path, which has a distance and a Vector of PathSection (basically steps between points) that you need to take to get from "from" to "to".

`public Path getClosestPelletPath(int fromX, int fromY) `

allows you get get the path from point "from" to the closes pellet. All shortest paths are calculated using Dijkstra's shortest path algorithm.

Check out the [AIPlayerAvoider](https://github.com/jonasberlinma/AI-Pacman/blob/master/src/main/java/edu/ucsb/cs56/projects/games/pacman/AIPlayerAvoider.java) for a simple implementation using the GridWalker.


