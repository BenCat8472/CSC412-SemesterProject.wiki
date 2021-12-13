This page describes various auxiliary math functions used in the project.

## gcd
The greatest common denominator, or gcd, of two numbers is the largest integer that evenly divides both.\
It can be calculated using [the Euclidean algorithm](https://en.wikipedia.org/wiki/Euclidean_algorithm) via iterative division (or modulo as is used here).
```
function gcd(integer a, integer b)
    while b is not 0
        a = a mod b
        swap(a, b)

    return a
```

## Extended gcd
The extended gcd algorithm calculates the gcd but additionally keeps track of the coefficients involved in each step so that the gcd can be expressed as a linear combination of the inputs. That is, the extended gcd also calculates `x` and `y` such that <img src="https://latex.codecogs.com/gif.image?\dpi{110}&space;\bg_white&space;\inline&space;\gcd(a,b)=x\cdot&space;a&plus;y\cdot&space;b" title="\bg_white \inline \gcd(a,b)=x\cdot a+y\cdot b" />.
```
function extended_gcd(integer a, integer b)
    x = 1
    y = 0
    next_x = 0
    next_y = 1

    while b is not 0
        quotient = a / b

        temp = next_x
        next_x = x - quot * next_x
        x = temp

        temp = next_y
        next_y = y - quot * next_y
        y = temp

        a = a mod b
        swap(a, b)

    return a, x, y
```

## Primitive root test
A number `p` is said to be a primitive root modulo a prime `n` if its powers generate all non-zero elements modulo `n`, i.e., <img src="https://latex.codecogs.com/gif.image?\dpi{110}&space;\bg_white&space;\inline&space;\left\{p^i\pmod&space;n\middle|i\in\mathbb{N}\right\}=\mathbb{Z}_n\setminus\{0\}" title="\bg_white \inline \left\{p^i\pmod n\middle|i\in\mathbb{N}\right\}=\mathbb{Z}_n\setminus\{0\}" />.\
The pseudo-code is as follows:
```
function is_primitive_root_of(integer p, integer n)
    let field = { i mod n | i is an integer } \ { 0 }

    x = p
    do
        field = field \ { x }
        x = x * p mod n
    while x is not in { 0, p }

    if |field| = 0
        return true
    else
        return false
```
The test can be performed by listing the integers `mod n` (less `0`) and then removing powers of `p` modulo `n` until a cycle is hit, i.e., `p` loops back on itself or hits `0`. If the list is empty, then `p` must be a primitive root modulo `n`.