# FenwickTree
## Overview
- [`FenwickTree`](https://cp-algorithms.com/data_structures/fenwick.html) is a data structure that supports prefix range operation in logarithmic complexity time with point update, and is very useful for computing range sum query.
- Similarly to [`SegmentTree`](https://github.com/polarity-cf/compe.js/wiki/Segment-Tree), `FenwickTree` has 2 main components:
> + `identityValue`: The null value of combination, usually `0`.
> + `merger`: Takes in the node value and the data to be updated, returns the new node value. By default, it is `(a, b) => a + b`.
- The default `FenwickTree` supports range sum query.
## Functionalities
### `O(n)`
- `FenwickTree(elemCount: number, identityValue?, merger?)`: Create a new instance of `FenwickTree` that supports an array of `elemCount` values (0-indexed).
### `O(log(n))`
- `query(index: number)`: Returns the query on range [0, index].
- `update(index: number, delta)`: Update the value at index to `merger(tree[index], delta)`.
## Example
```
let t = new FenwickTree(6); // t = [0, 0, 0, 0, 0, 0]
t.update(3, 5); // t = [0, 0, 0, 5, 0, 0]
t.update(1, 3); // t = [0, 3, 0, 5, 0, 0]
t.update(4, -1); // t = [0, 3, 0, 5, -1, 0]
t.query(5); // > 7
t.query(1); // > 3
t.query(3); // > 8

// range XOR query
let rangeXORQuery = new FenwickTree(6, 0, (a, b) => a^b);
```
