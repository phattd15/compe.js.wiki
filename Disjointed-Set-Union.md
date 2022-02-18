# DSU
## Overview
- Disjointed Set Union (DSU) is a data structure that provides the following capabilities. We are given several elements, each of which is a separate set. A DSU will have an operation to combine any two sets, and it will be able to tell in which set a specific element is. 
- Some of the functions here has the average complexity of `O(a(n))` where `a(n)` is the inversed ackermann function but it can hardly exceeds `2` so we will consider them run in constant time complexity on average.

## Functionalities
### `O(1)` 
- `group(u: number)`: Returns the index of the leader in `u`'s group.
- `join(a: number, b: number)`: Joins `a` and `b` if they aren't in the same group. Returns true if the merge was successful, else false.
- `size(u: number)`: Returns the size of `u`'s group.
### `O(n)`
- `DSU(size: number)`: Initialize the data structure with `size` elements (1-indexed but you can still access the 0 element).

## Example
```
let dsu = new DSU(5); // (1), (2), (3), (4), (5)
dsu.join(1, 3); // (1, 3), (2), (4), (5)
                // > true
dsu.join(2, 5); // (1, 3), (2, 5), (4)
                // > true
dsu.join(5, 4); // (1, 3), (2, 4, 5)
                // > true
dsu.group(1); // > 1
dsu.group(2); // > 2
dsu.group(3); // > 1
dsu.group(4); // > 2
dsu.group(5); // > 2
dsu.join(2, 4); // (1, 3), (2, 4, 5)
                // > false
dsu.size(4); // > 3
```
