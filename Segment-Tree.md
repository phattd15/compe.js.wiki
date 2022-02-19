# SegmentTree

## Overview
- [Segment tree](https://cp-algorithms.com/data_structures/segment_tree.html) is a data structure that help solving range query point update. In this library, the default segment tree helps solving range sum point update query.
- Segment tree requires 2 main components:
+ `merger`: The combination function that takes in 2 node values and returns the combined value of their parent. The default `merger` is `(a, b) => a + b`.
+ `identityValue`: The null value of the `merger`, where `merger(x, identityValue) = x`. Here, by default, the identity value of sum should be `0`.
- This segment tree is 0-indexed and the 
## Functionalities
### `O(n)`
- `SegmentTree(elemCount: number, identityValue?, merger?, initValue?)`: Declare a new instance of segment tree with all functionalities. `elemCount` is the size of length of the supported range. `initValue` if passed then it should be the an array of initial values of all element in that range.

