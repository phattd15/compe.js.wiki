# Tree
## Overview
- This class inherits directly from `Graph`.

## Functionalities
- `Tree(vertices: number, root: number)`: Initialize the tree with `vertices` vertices and the `root`.
- `root`: The root of the tree.
- `childCount`: The array of children count in subtree of each node's subtree.
- `distance`: The array of distance from each node to the root (if the graph is weighted).
- `distRoot`: The array of number of nodes from each node to the root.
- `setupDist()`: Setup the `childCount`, `distance` and `distRoot`.
- `setupLCA()`: Setup to calculate Lowest Common Ancestor later.
- `getLCA(u): number, v: number)`: Returns the Lowest Common Ancestor of node `u` and `v`.

## Example
```
//    0
//   / \
//  1   2
//     / \
//    3   4
let tree = new Tree(5, 0);
tree.addBiEdge(0, 1);
tree.addBiEdge(0, 2);
tree.addBiEdge(2, 3);
tree.addBiEdge(2, 4);

tree.setupDist();
tree.par; // > [ -1, 0, 0, 2, 2 ]
tree.distRoot; // > [ 0, 1, 1, 2, 2 ]

tree.setupLCA();
tree.getLCA(3, 4); // > 2
tree.getLCA(1, 4); // > 0
tree.getLCA(2, 3); // > 2
```