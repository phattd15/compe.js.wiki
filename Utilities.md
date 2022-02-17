# Utilities

## Overall
- Most of the functions here are taken from the `std` namespace from C++ so you might find it similar. 

## Builtin Functions
- They are all **builtin** functions and can be called directly in the `main` function.

### `min(a: number, b: number)`
- Returns the minimum number between the two numbers.

### `max(a: number, b: number)`
- Returns the maximum number between the two numbers.

### `gcd(a: number, b: number)`
- Returns the greatest common divisors between the two numbers.

### `maxElement(elem: number[])`
- Returns an object `{ res, pos }` where `res` is the maximum value and `pos` is the index of that element.

### `minElement(elem: number[])`
- Returns an object `{ res, pos }` where `res` is the minimum value and `pos` is the index of that element.

### `copy(elem: any)`
- Returns a deepcopy of an element, whether it is an object or not.

### `array(value: any, ...dimensions: numbers[])`
- Returns a multidimensional array, initialize the cell value with `value`.
```
// Example:
array(3, 5); // > [3, 3, 3, 3, 3]
array('a', 2, 3); // > [['a', 'a', 'a'], ['a', 'a', 'a']]
array(0, 2, 2, 2); // > [[[0, 0], [0, 0]], [[0, 0], [0, 0]]]
array({a: 3, b: 5}, 4); // > [{a: 3, b: 5}, {a: 3, b: 5}, {a: 3, b: 5}, {a: 3, b: 5}]
```

### `sqrt(num: number)`
- Returns the square root value of `num`.

### `ceil(num: number)`
- Returns the ceiling value of `num`.

### `floor(num: number)`
- Returns the floor value of `num`.

### `abs(num: number)`
- Returns the absolute value of `num`.

### `log(x: number)`
- Returns the natural logarithm value of `x`;

### `log(x, y)`
- Returns log<sub>x</sub><sup>y</sup>.
- Note that the function might not returns an integer due to precision error.

### `popCount(x)`
- Returns the number of `1` bits in the binary representation of `x`.

### `popCount32(x)`
- Returns the number of `1` bits in the binary representation of `x` if `x` can be represented in 32 bits.

## Override Functions
- These functions are overrided to make using the tool easier and make it closer to C++.

### `Array.sort(comparator?)`
- You can use sort like normal `Array.sort()`.
- When passing the comparator, the function should take in 2 numbers and return true if the former one appears before the later one after the array being sorted.
```
// Example:
let x = [3, 1, 4, 5, 2];
x.sort(); // x = [1, 2, 3, 4, 5]
// Now sort the array in the reverse order;
x.sort((a, b) => a > b); // x = [5, 4, 3, 2, 1]
```

## Constants
### `INT_MAX = Number.MAX_SAFE_INTEGER = 9007199254740991 = (2^53) - 1`

### `INT_MIN = Number.MIN_SAFE_INTEGER = -9007199254740991 = 1 - (2^53)`

### `PI = Math.PI = 3.141592653589793`