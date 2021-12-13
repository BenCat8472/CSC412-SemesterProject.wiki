# Primality Testing
While there are many methods for primality testing, here we discuss the deterministic Miller-Rabin test.

## Pseudo-code
```
function Miller-Rabin(integer n)
    if n <= 1 or n is even
        return false

    let r and d be integers such that n = 2^r * d + 1 and d is odd

    for each prime a such that a <= min(n - 2, floor(2 * log(n)^2))
        x = a^d mod n

        if x != 1
            for j in [0, r - 1)
                x = x^2 mod n
                if x == n - 1
                    break

            if x != n - 1
                return false

    return true
```

## Reasoning
If `n` is prime, then it follows that `1` has two roots `(mod n)`, namely `1` and `-1`.\
Since <img src="https://latex.codecogs.com/gif.image?\dpi{110}&space;\bg_white&space;\inline&space;n-1=2^r\cdot&space;d" title="\bg_white \inline n-1=2^r\cdot d" /> it follows from Euler's Theorem that, <img src="https://latex.codecogs.com/gif.image?\dpi{110}&space;\bg_white&space;\inline&space;a^{n-1}=a^{2^r\cdot d}\equiv1\pmod{n}" title="\bg_white \inline a^{n-1}=a^{2^r\cdot d}\equiv1\pmod{n}" />.\
Therefore, we may take the successive square roots of `1` by decrementing `r`.\
It follows then, that if `n` is prime each element of the sequence,
* <img src="https://latex.codecogs.com/gif.image?\dpi{110}&space;\bg_white&space;\inline&space;a^{2^r\cdot&space;d},a^{2^{r-1}\cdot&space;d},...,a^d" title="\bg_white \inline a^{2^r\cdot d},a^{2^{r-1}\cdot d},...,a^d" />
must be a root of `1`.

The algorithm starts with <img src="https://latex.codecogs.com/gif.image?\dpi{110}&space;\bg_white&space;\inline&space;a^d" title="\bg_white \inline a^d" /> and works upwards by successive squaring, searching for a non-root element which becomes a root, i.e., a value which is not a square root of `1 (mod n)` but which squares to `1 (mod n)`. If such a values is found, `n` cannot be prime.

This does not prove `n` is prime, since a different value for `a` might find a root that was missed. Multiple values for the base `a` may be tried randomly for a probabilistic approach; however, the deterministic variant assumes the generalized Riemann hypothesis which limits the possible generating elements to those less than <img src="https://latex.codecogs.com/gif.image?\dpi{110}&space;\bg_white&space;\inline&space;2\cdot(\ln&space;n)^2" title="\bg_white \inline 2\cdot(\ln n)^2" />.

In practice, most composites are found very quickly (`a = 2` is sufficient for most numbers), so the exhaustive algorithm is only run when `n` is prime.

# Random Prime Generation
We seek to generate a random prime of `b` to `b + 1` bits.\
We do so by random selection according to the following pseudo-code:
```
function random_prime(integer b)
    b0 = 2^b

    do
        p = b0 - 1 + (rand() mod b0)
    while p is not prime

    return p
```
where `rand()` generates a random bitstring which may be at least `b + 1` digits long.

While this method is relatively inefficient, it avoids many pitfalls other algorithms might encounter in terms of predictability. Assuming that `rand()` is suitable secure, there is no information which my hint at the value of `p` from `b` other than the basic assertion that <img src="https://latex.codecogs.com/gif.image?\dpi{110}&space;\bg_white&space;\inline&space;2^b-1\le&space;p\le2^{b&plus;1}-1" title="\bg_white \inline 2^b-1\le p\le2^{b+1}-1" />, e.g., `p` is not necessarily the first, nor last, nor median, etc. prime within the range, nor is the algorithm biased towards primes which occur after large gaps (as a seeded linear scan would be).

# Factoring
## Fermat’s method
### Description
Fermat's factorization method may be described as follows:
```
function Fermat-method(integer n)
    a = ceiling(sqrt(n))
    b = a * a - n

    while b is not a perfect square
        a = a + 1
        b = a * a - n

    return a - sqrt(b)
```
where `n` is an odd composite and not a perfect square (testing whether `n` is even or a perfect square can be added to the beginning of the algorithm if needed).

The main limitation to Fermat's method is its time complexity which is no better than trial division for prime `n`.

### Reasoning
Given an odd composite number `n` it is guaranteed to be representable as a difference of squares:
* <img src="https://latex.codecogs.com/gif.image?\dpi{110}&space;\bg_white&space;\inline&space;n=x\cdot&space;y=(\frac{x&plus;y}{2})^2-(\frac{x-y}{2})^2=a^2-b^2" title="\bg_white \inline n=x\cdot y=(\frac{x+y}{2})^2-(\frac{x-y}{2})^2=a^2-b^2" />
Fermat's method scans values for `a` and corresponding values for `b`, until an integer value for `b` is found, which gives the factorization:
* <img src="https://latex.codecogs.com/gif.image?\dpi{110}&space;\bg_white&space;\inline&space;n=a^2-b^2=(a&plus;b)\cdot(a-b)" title="\bg_white \inline n=a^2-b^2=(a+b)\cdot(a-b)" />

## Pollard's rho algorithm
### Description
```
function Pollard-rho(integer n)
    a = 2
    d = 1

    do
        x = a
        y = a

        do
            x = g(x)
            y = g(g(y))
            d = gcd(abs(x - y), n)
        while d = 1

        a = a + 1
    while d = 1 or d = n

    return d
```
where `g(x)` is some polynomial function `mod n`, e.g., <img src="https://latex.codecogs.com/gif.image?\dpi{110}&space;\bg_white&space;\inline&space;g(x)=x^2&plus;1\pmod{n}" title="\bg_white \inline g(x)=x^2+1\pmod{n}" />.

### Reasoning
Because `g(x)` is modulo `n`, the sequence `a, g(a), g(g(a)), ...` will cycle at some point; thus, the sequence of `x`s and `y`s cycle, only the `y`s cycle twice as fast.\
If `n` is composite, eventually `x` and `y` will form a pair which differ by some factor of `n`, i.e., <img src="https://latex.codecogs.com/gif.image?\dpi{110}&space;\bg_white&space;\inline&space;\gcd(|x-y|,n)\ne1" title="\bg_white \inline \gcd(|x-y|,n)\ne1" />, which yields a factor of `n`.\
(it may be the case that `x` and `y` vary by a multiple of `n`, i.e., `gcd(0, n) = n`, which yields the trivial factor `n`, so a different `a` must be used to find a non-trivial factor)

## Pollard's p - 1 algorithm
### Description
```
function Pollard-p-1(integer n)
    a = 2
    d = 1
    B = 0

    do
        B = B + 1
        b = a^(B!) mod n
        d = gcd(b - 1, n)
    while not 1 < d < n

    return d
```

### Reasoning
From Fermat's Theorem we know, <img src="https://latex.codecogs.com/gif.image?\dpi{110}&space;\bg_white&space;\inline&space;a^{k\cdot(f-1)}=1\pmod{f},k\in\mathbb{N}" title="\bg_white \inline a^{k\cdot(f-1)}=1\pmod{f},k\in\mathbb{N}" />, where `a` and `f` are relatively prime. It follows then that <img src="https://latex.codecogs.com/gif.image?\dpi{110}&space;\bg_white&space;\inline&space;b-1=a^{k\cdot(f-1)}-1" title="\bg_white \inline b-1=a^{k\cdot(f-1)}-1" /> is divisible by `f`, so `gcd(b - 1, n)` yields a factor of `n`.\
The trick is to find a large exponent for `a` such that it contains a factor of one less a factor of `n`, i.e., it can be expressed as <img src="https://latex.codecogs.com/gif.image?\dpi{110}&space;\bg_white&space;\inline&space;k\cdot(f-1),k\in\mathbb{N}" title="\bg_white \inline k\cdot(f-1),k\in\mathbb{N}" /> where `f` is a factor of `n`. We do this by using a factorial as the exponent of `a` so that it has many unique factors.

## Shank's Square Forms
### Description
Shank's Square Forms Factorization is an improvement on Fermat's method which more judiciously finds pairs `(x, y)` such that <img src="https://latex.codecogs.com/gif.image?\dpi{110}&space;\bg_white&space;\inline&space;x^2=y^2\pmod{n}" title="\bg_white \inline x^2=y^2\pmod{n}" />, in order to check for factors.
```
function Shanks-square-forms(integer n)
    if n is a perfect square
        return sqrt(n)

    candidate = 1
    k = 1
    do
        P0 = sqrt(k * n)
        Q0 = 1
        Q1 = k * n - P0^2

        Pi = P0;
        Pl = P0;
        Ql = Q0;
        Qi = Q1;

        int i = 2
        while true
            bi = (P0 + Pl) / Qi
            Pi = bi * Qi - Pl
            Qn = Ql + bi * (Pl - Pi)

            if i is even and Qn is a perfect square
                break

            Ql = Qi
            Qi = Qn
            Pl = Pi
            i = i + 1

        r = sqrt(Qn)
        b0 = (P0 - Pi) / r
        P0 = b0 * r + Pi
        Q0 = r
        Q1 = k * n - P0^2 / Q0

        Pi = P0
        Pl = P0
        Ql = Q0
        Qi = Q1

        while true
            bi = (P0 + Pl) / Qi
            Pi = bi * Qi - Pl
            Qn = Ql + bi * (Pl - Pi)

            if |Pi| = |Pl|
                break

            Ql = Qi
            Qi = Qn
            Pl = Pi

        k = k + 1
        candidate = gcd(Pi, n)
    while not 1 < candidate < n

    return candidate
```

### Reasoning
The algorithm searches for successive pairs `(x, y)` such that <img src="https://latex.codecogs.com/gif.image?\dpi{110}&space;\bg_white&space;\inline&space;x^2=y^2\pmod{n}" title="\bg_white \inline x^2=y^2\pmod{n}" />. If <img src="https://latex.codecogs.com/gif.image?\dpi{110}&space;\bg_white&space;\inline&space;1<\gcd(x-y,n)<n" title="\bg_white \inline 1<\gcd(x-y,n)<n" />, then a non trivial factor of `n` has been found.

# RSA
The Rivest–Shamir–Adleman algorithm (RSA) is a [public key cryptosystem](https://en.wikipedia.org/wiki/Public-key_cryptography) which relies on the difficulty of calculating the discrete modular logarithm. RSA using a public key system is a departure from prior cryptosystems (like DES or AES) in that it uses an asymmetric key scheme, i.e., the encryption and decryption keys are not the same which allows the public (encryption) key to be safely released without compromising the system.

## Overview
At base, Rivest–Shamir–Adleman (RSA) is a relatively simply algorithm which relies on some modular arithmetic theorems for correctness.\
Encryption and decryption are as follows:
* <img src="https://latex.codecogs.com/gif.image?\dpi{110}&space;\bg_white&space;\inline&space;Encrypt(m,e,n)=m^e\pmod{n}=c" title="\bg_white \inline Encrypt(m,e,n)=m^e\pmod{n}=c" />
* <img src="https://latex.codecogs.com/gif.image?\dpi{110}&space;\bg_white&space;\inline&space;Decrypt(c,d,n)=c^d\pmod{n}=m" title="\bg_white \inline Decrypt(c,d,n)=c^d\pmod{n}=m" />
where:
* `m` is the plaintext,
* `e` is the encryption key,
* `c` is the ciphertext,
* `d` is the decryption key, and
* `n` is a special modulus
(`e` and `n` are public information; `d` is secret)

## Background
In order for RSA to work, the following relation must hold:
* <img src="https://latex.codecogs.com/gif.image?\dpi{110}&space;\bg_white&space;\inline&space;(m^e)^d=m\pmod{n}" title="\bg_white \inline (m^e)^d=m\pmod{n}" />
so arbitrary values for the keys and `n` will not work.

RSA relies on Euler's Theorem to find values for the keys `e` and `d`. Euler's Theorem states that:
* <img src="https://latex.codecogs.com/gif.image?\dpi{110}&space;\bg_white&space;\inline&space;a^{\phi(n)}&space;=&space;1&space;\pmod{n}" title="\bg_white \inline a^{\phi(n)} = 1 \pmod{n}" />
where `a` and `n` are relatively prime and `ϕ` is [Euler's totient function](https://en.wikipedia.org/wiki/Euler%27s_totient_function).
The totient function, `ϕ(n)`, gives the number of integers up `n` that are relatively prime to `n`.\
The fundamental requirement of RSA can then be stated as follows:
* <img src="https://latex.codecogs.com/gif.image?\dpi{110}&space;\bg_white&space;\inline&space;d\cdot&space;e&space;=&space;1&space;\pmod{\phi(n)}" title="\bg_white \inline d\cdot e = 1 \pmod{\phi(n)}" />
When this relation holds, encryption and decryption can be done since:
* <img src="https://latex.codecogs.com/gif.image?\dpi{110}&space;\bg_white&space;\inline&space;(a^{d})^e=a^{de}=a^{1&plus;k\cdot\phi(n)}=a\cdot(a^{\phi(n)})^k=a\cdot&space;1^k=a\pmod{\phi(n)},k\in\mathbb{N}" title="\bg_white \inline (a^{d})^e=a^{de}=a^{1+k\cdot\phi(n)}=a\cdot(a^{\phi(n)})^k=a\cdot 1^k=a\pmod{\phi(n)},k\in\mathbb{N}" />
via Euler's Theorem.

## Security
### The Discrete Logarithm Problem
There are no known algorithms for _efficiently_ computing `m` in the equation:
* <img src="https://latex.codecogs.com/gif.image?\dpi{110}&space;\bg_white&space;\inline&space;c=m^e\pmod{n}" title="\bg_white \inline c=m^e\pmod{n}" />
where `c`, `e`, and `n` are known.\
This is known as the discrete logarithm problem and prevents a brute force calculate of the plaintext, `m`, from the ciphertext, `c`.

### Euler's Totient Function and Factoring `n`
The keys are secure due to the properties of `ϕ(n)`, which prevent `d` from being calculated from `e`.\
Let `n = pq` where `p` and `q` are the only prime factors of `n`, then it can be shown that `ϕ(n) = (p-1)(q-1)`.\
So, it is trivial to calculate `ϕ(n)` if `p` and `q` are known, but if `p` and `q` are unknown, then `n` must first be factored (or otherwise an equivalently difficult process must be used to find `ϕ(n)`, e.g., brute force would require calculating `gcd(x, n)` for `1 < x < n`).\
`ϕ(n)` must be known in order to calculate `d` from `e` or vice versa as they are each other's multiplicative inverse `mod ϕ(n)` and have no other significant relationship.

Typically, `p` and `q` (and thus `n`) are quite large (hundreds of digits long) and so factoring `n` efficiently is not feasible.

## Key generation
A set of RSA keys can then be generated as follows:
1. Generate two 'large' primes `p` and `q`, and let `n = pq`
2. Pick a value for `e` such that <img src="https://latex.codecogs.com/gif.image?\dpi{110}&space;\bg_white&space;\inline&space;3<e<n,e\ne&space;p,&space;e\ne&space;q" title="\bg_white \inline 3<e<n,e\ne p, e\ne q" />
3. Compute <img src="https://latex.codecogs.com/gif.image?\dpi{110}&space;\bg_white&space;\inline&space;d=e^{-1}&space;\pmod{\phi(n)}" title="\bg_white \inline d=e^{-1} \pmod{\phi(n)}" />, i.e., `d` is the multiplicative inverse of `e (mod n)` (`d` is guaranteed to exist since `gcd(e, n) = 1`)

The encryption key, `e`, and the modulo `n` can then be released publicly.