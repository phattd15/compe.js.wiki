### LazySegmentTree

## Overview

- `LazySegmentTree` is an update version from [`SegmentTree`](https://github.com/polarity-cf/compe.js/wiki/Segment-Tree) where we can now made update on range while retaining the `O(log(n))` time complexity by doing lazy propagation. Here, we will have a lazy value to be passed from parent to child, indicating the update data that hasn't been processed yet.
- Inheriting the old properties of `SegmentTree`, `LazySegmentTree` requires a few more properties:
> + `pusher`: The function that takes in (lazyData, lazyData), update the lazy data in child, passing from the direct parent node.
> + `modifier`: The function that takes in (nodeValue, lazyData), update the node value from its lazy data. 
> + `identityLazy`: The null value of lazy, where `pusher(childLazy, identityLazy) = childLazy`, indicate that the node that has lazy data of `identityLazy` is up to date.

## Functionalities
### `O(n)`
- `LazySegmentTree(elemCount: number, identityValue, merger, identityLazy, pusher, modifier, initValue)`: Similar to the constructor of [`SegmentTree`](https://github.com/polarity-cf/compe.js/wiki/Segment-Tree), but now having 3 more properties. For detail please check the example.
### `O(log(n))`
- `set(index: number, value: any)`: Set the the element at index to `value`.
- `get(index: number)`: Get the value at index.
- `query(left: number, right: number)`: Get the range query on [left, right]
- `update(left: number, right: number, delta)`: Applies the operation with payload of `delta` on range [left, right].
### `O(1)`
- `all()`: Returns the query on the whole array.
## Example
```
// Get range max, update range with adding delta to each elements.
let initValue = array(0, 10); // [0, 0, 0, 0, 0, 0, 0, 0, 0, 0];
let t = new LazySegmentTree(
  10, // Size of array
  INT_MIN, // Infinity negative is the identity value of sum
  0, // Identity lazy, since adding zero is still zero
  (a, b) => a + b, // Stacking lazy value from parent to child with sum
  (nodeValue, lazyData) => nodeValue + lazyData, // If the whole range is added with lazyData, the maximum element should also increase by that much.
  initValue // Init value
);
// The remaining functionalities are similar
```