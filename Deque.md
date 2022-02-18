# `Deque`
## Overview
- Is a double-ended queue that elements can be added to or removed from either the front (left) or back (right). 
- Can be used as a Queue or Stack. 
- The syntax is similar to of C++.

## Functionalities
### `O(1)`
- `Deque(value?)`: Declare a new Deque instance. If an array is given, it will initialize with the content of that array.
- `front()`: Returns element at the front, the leftmost element.
- `back()`: Returns element at the back, the rightmost element.
- `push(value)`: Pushes an element to the back (right) of the deque.
- `pushFront(value)`: Pushes an element to the back (right) of the deque.
- `clear()`: Clears the whole deque.
- `at(index: number)`: Returns the element at `index` (0-indexed) starting from the left.
- `size`: Returns size of the deque.
- `pop()`: Remove the back (rightmost) element and return that element.
- `popFront()`: Remove the front (leftmost) element and return that element.
### `O(n)`
- `has(value)`: Returns a boolean to check if `value` exists in the deque.
- `insert(index: number, value)`: Insert value at the index.
- `delete(index: number)`: Delete the element at the index.
- `reverse()`: Reverse the whole deque.
## Example
```
let q = new Deque(); // q = []
q.push(3); // q = [3]
q.push(5); // q = [3, 5]
q.push(7); // q = [3, 5, 7]
q.pushFront(9); // q = [9, 3, 5, 7]
q.pop(); // q = [9, 3, 5]
         // > 7
q.pushFront(12); // q = [12, 9, 3, 5, 7]
q.popFront(); // q = [9, 3, 5, 7]
              // > 12
q.at(2); // > 5
q.size; // 4
q.reverse(); // q = [7, 5, 3, 9]
q.clear(); // q = []
```

