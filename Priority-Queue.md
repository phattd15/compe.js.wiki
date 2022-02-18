# Priority Queue

## Overview
- Is a data structure that supports pushing elements into it and returns the element with highest priority (by default, should returns the biggest element).
- The syntax is similar of C++ `priority_queue`.

## Functionalities

### `O(1)`
- `PriorityQueue(comparator?)`: Declare a new instance of Priority Queue. The comparator is a function that defines the priority of the elements. It takes in 2 elements and return true if the former one has lower priority than the later one. By default, the comparator is `(a, b) => a < b`, which means the biggest element has the highest priority.
- `size`: Returns the size of the Priority Queue.
- `top`: Returns the element with highest priority.

### `O(log(n))`
- `push(newElem)`: Push the `newElem` to the data structure.
- `pop()`: Remove the element with highest priority and return that element.

## Example
```
let pq = new PriorityQueue();
pq.push(5); // pq = [5]
pq.push(3); // pq = [3, 5]
pq.push(7); // pq = [3, 5, 7]
pq.push(1); // pq = [1, 3, 5, 7]
pq.top; // > 7
pq.size; // > 4
pq.pop(); // pq = [1, 3, 5]
          // > 7
pq.pop(); // pq = [1, 3]
          // > 5
```