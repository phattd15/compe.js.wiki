# DFS
## Overview
- Unfortunately, JS stack size is usually insufficient for traditional recursive dfs to work. Therefore, we tried to generalize the stack-based dfs method, and will demonstrate it here (Along with the actual source code).
```
/**
 * Process the DFS on the graph
 * @param graph
 * @param source Source node
 * @param preFn The function to process before propagating from the node
 * @param postFn The function to process after propagating from the node
 */
type preVisit = (current: number, graph: Graph) => void;
type postVisit = (current: number, graph: Graph) => void;
const dfs = (graph: Graph, source: number, preFn: preVisit, postFn: postVisit): void => {
  let stack = new Deque();
  stack.push(source);
  while (stack.size) {
    let u = stack.back;
    if (!graph.vis[u]) {
      graph.vis[u] = true;
      preFn(u, graph); // Before propagating
      for (let edge of graph.g[u])
        if (!graph.vis[edge.to]) {
          graph.par[edge.to] = u;
          stack.push(edge.to);
        }
    } else {
      postFn(u, graph); // After propagating
      stack.pop();
    }
  }
};
```
- As you can see, the source code has 2 important parts, the `preVisit` and `postVisit` function. Along with dynamic programming method, you should be able to solve most easy level problems, which is what this library aiming to.
- We recommend you to code the dfs yourself.