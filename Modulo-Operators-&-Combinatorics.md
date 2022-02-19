# Modular Operators & Combinatorics

## Builtin modular operators
### Overview

- Many of the competitive programming problems require the user to calculate the answer in modulo in order to avoid overflowing. And therefore, this library provides you with several builtin functions to help calculating number in modulo.

- These functions require you to set the global mod through the `setMod` function. But by default, `mod` is set to `998244353`.

- Please take not that only use these functions with "mod safe" integers (`0 <= number < mod`).

### Functionalities
#### `O(1)`
- `setMod(mod: number)`: Set the global mod for the code to be `mod`.
- `add(...args: number[])`: Returns the sum of arguments but after modulo division.
- `sub(a: number, b: number)`; Returns `((a - b)%mod + mod)% mod`
- `mul(...args: numbers[])`: Returns the product of arguments but after modulo division.
#### `O(log(n))`
- `pow(base: number, exponent: number)`: Returns `base` to the power of `exponent` after modulo division.
- `inv(x: number)`: Returns the inverse modulo of x.

## Combinatorics
### Overview
- In competitive programming, sometimes we need to calculate binomial coefficient and factorial for some certain combinatorics problem. Therefore, we provides a fast combinatorics calculation.
- In order to calculate binom, `binomSetup` needs to be called first.
### Functionalities
#### `O(n)`
- `binomSetup(maxRange = 1000000, enableFastBinom = false)`: Precalculate the factorial and the binomial coefficient. `maxRange` denotes the maximum range of binomial coefficient or factorial will be needed. `enableFastBinom` is an option that enable faster calculation on binomial coefficient.
#### `O(1)`
- `fact(x: number)`: returns `x! % mod`.
- `binom(n, k)`: returns `nCk % mod`.