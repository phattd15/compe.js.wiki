# Graph

## Functionalities
- `Graph(vertices: number)`: Initialize a graph with `vertices` vertices. 0-indexed.
- `addEdge(from: number, to: number, prop?: any)`: Add a directional edge from `from` to `to`, with `prop` as an object containing properties about that edge. If the edge has weight, then you can pass `weight` to the prop object.
- `addBiEdge(from: number, to: number, prop?: any)`: Add a directional edge from `from` to `to`, with `prop` as an object containing properties about that edge. If the edge has weight, then you can pass `weight` to the prop object.
- `g`: The adjacency list of the graph, an array containing neighbor arrays of each node.
- `vis`: The array of visit state of node.
- `par`: The array of parent node.
-  `reset()`: Reset `vis` and `par` array.