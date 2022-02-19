# SegmentTree

## Overview
- [Segment tree](https://cp-algorithms.com/data_structures/segment_tree.html) is a data structure that help solving range query point update. In this library, the default segment tree helps solving range sum point update query.
- Segment tree requires 2 main components:
> + `merger`: The combination function that takes in 2 node values and returns the combined value of their parent. The default `merger` is `(a, b) => a + b`.
> + `identityValue`: The null value of the `merger`, where `merger(x, identityValue) = x`. Here, by default, the identity value of sum should be `0`.
- This segment tree is 0-indexed and the 
## Functionalities
### `O(n)`
- `SegmentTree(elemCount: number, identityValue?, merger?, initValue?)`: Declare a new instance of segment tree with all functionalities. `elemCount` is the size of length of the supported range. `initValue` if passed then it should be the an array of initial values of all element in that range.
- `get(index: number)`: Return element at index if index is passed, else will return the whole array.
### `O(log(n))`
- `set(index: number, value: any)`: Set the the element at index to `value`.
- `query(left: number, right: number)`: Returns the operation on the range [left, right].
### `O(1)`
- `all()`: Returns the operation on the whole range.

## Example
```
let t = new SegmentTree(5); // t = [0, 0, 0, 0, 0]
t.set(2, 3); // t = [0, 0, 3, 0, 0]
t.set(4, 2); // t = [0, 0, 3, 0, 2]
t.query(1, 4); // > 5
t.set(1, -4); t = [0, -4, 3, 0, 2]
t.query(1, 2); // > -1
t.all(); // > 1
t.get(4); // > 2
t.get(); // > [0, -4, 3, 0, 2]

let rangeMinPointUpdate = new SegmentTree(10, INT_MAX, min);
let rangeMaxPointUpdate = new SegmentTree(10, INT_MIN, max);
let rangeGCDPointUpdate = new SegmentTree(10, 0, gcd);
let rangeXORPointUpdate = new SegmentTree(10, 0, (a, b) => a^b); 
```

