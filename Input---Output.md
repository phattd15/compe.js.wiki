# Input / Output

## Reading
### Overall
This library provides reading methods in a similar way to `nextInt()` in Java and `cin` in C++. Since there are 3 main data types to read, we provides 3 **builtin** functions to read input.
### `rnum(num?: number)`
- If num is not provided, it will return the next number in the input buffer.
- If num is provided, it will return the array of next `num` numbers.
```
// Example:
// Supposed that the input is `4 5 3 2 7 2 3`
let x = rnum(); // x = 4
let arr = rnum(x); // arr = [5, 3, 2, 7] 
let [n, m] = rnum(2); // n = 2; m = 3
```
### `rstr(num?: number)`
- Similar to rnum, but now it reads string.
### `rbig(num?: number)`
- Similar to rnum, but now it reads BigInt.

## Writing
### Overall
This library provides a **builtin** writing method similar to `cout` in C++, by simply prints out the arguments but stringified.
### `print(...args: any)`
- Print elements to the console.
```
// Example:
let x = 3;
let y = "cat";
print(x); // > 3
print(y); // > cat
print(x, " ", y, "s") // > 3 cats
print(x, "\n", y) // > 3
                       cat
```