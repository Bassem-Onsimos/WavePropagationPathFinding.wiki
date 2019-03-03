# Wave Propagation Path Finding

This program finds the shortest path between a start point and an end point using the wave propagation algorithm. Locations are mapped into a 2D grid, with 8-way connectivity. The path is updated in real-time upon each move.

This is implemented in Java, using my game engine (AdvancedGameEngine).

## Notations:

### Colors:
* Green Tile: start point
* Blue Tile: end point (destination)
* Red Tile: open cell (can be passed through)
* Grey Tile: wall
* Yellow Line: shortest path between the start point and the end point
### Numbers: 
The number displayed on the top-left corner of the cell indicates the distance (number of steps) between the cell and the end point. (with a minimum of 1, at the end point itself)

**Exceptions:** 0 indicates an unreachable cell, while -1 indicates a wall.

## Controls:
* Left click the start point and move the cursor to move it.
* Left click the end point and move the cursor to move it (end point can't be a wall).
* Right click a cell to toggle its state (wall/open).
* Press space bar to toggle wave propagation display (displays how the wave propagates from the end point to explore each cell in the grid)