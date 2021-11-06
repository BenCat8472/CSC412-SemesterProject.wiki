# Affine Cipher
## Description
An affine cipher is a cipher of the form:
* <img src="https://latex.codecogs.com/gif.latex?\bg_white&space;E(x)=a\cdot&space;x&plus;b\mod&space;m" title="E(x)=a\cdot x+b\mod m" />
With decryption:
* <img src="https://latex.codecogs.com/gif.latex?\bg_white&space;D(x)=a^{-1}\cdot(x-b)\mod&space;m" title="D(x)=a^{-1}\cdot(x-b)\mod m" />
where `a` and `b` are keys and `m` is the size of the alphabet used.

## Attack
Affine ciphers are vulnerable to plaintext attacks.\
Using two plaintext/ciphertext pairs, `E(x1) = y1`, `E(x2) = y2`, the system:
```
a * x1 + b = y1 mod m
a * x2 + b = y2 mod m
```
can be solved for `a` and `b`, yielding both the encryption and decryption algorithms.


# Vigenère Cipher
## Description
The Vigenère cipher is effectively a series of affine ciphers used in a repeating sequence. The cipher uses a key and a square table of the alphabet to map key/plaintext pairs to the ciphertext.

Algorithm:\
The key is repeated and paired with the plaintext.\
For example, let the key be `key` and the plaintext be `plaintext`, then they are paired to form:\
```
keykeykey
plaintext
```
The key/plaintext pairs are then used to index into the row and column of the Vigenère table:
|   | A | B | C | D | E |...|
|---|---|---|---|---|---|---|
|**A**| A | B | C | D |...|
|**B**| B | C | D |...|
|**C**| C | D |...|
|**D**| D |...|
|**E**|...|
|...|

e.g., `kp` -> `z`, `el` -> `p`, etc.

## Attack
The Vigenère cipher is susceptible to attack by frequency analysis. The frequency of periodic incidents can be used to guess at the key size. Once the key size is known, the cipher can be broken down as a series of affine ciphers which can each be broken in turn.

# Frequency calculation
In order to attack a cryptographic system, frequencey calculation can be used to probabalistically infer the encryption method. Assuming standard letter frequency of the language used, the frequency of letters in the cipher text can be calculated and used to guess at the substitutions used for encryption.

# ADFGX cipher
The core of the ADFGX cipher (or a similar one such as the ADFGVX cipher) is a table which maps each letters of the alphabet to a pair of letters, as well as a keyword.\
The original ADFGX cipher used the following table (note, `i` and `j` are merged):
|  	| A 	| D 	| F 	| G 	| X |
| -	| -	| -	| -	| -	| - |
| **A** | b 	| t 	| a 	| l 	| p |
| **D** | d 	| h 	| o 	| z 	| k |
| **F**	| q 	| f 	| v 	| s 	| n |
| **G**	| g 	| i/j 	| c 	| u 	| x |
| **X**	| m 	| r 	| e 	| w 	| y |

To encrypt, first map each letter to its corresponding row-column pair, e.g., `a` -> `AF`, `b` -> `AA`, `c` -> `GF`, etc.
The result is concatenated and written out in rows of the same length as the keyword.\
The columns are then sorted by the alphabetical ordering of the keyword.
Finally, the columns are written out as blocks of the ciphertext.

For example, take the plaintext `helloworld` with keyword `swordfish`:
1. Step one, map the alphabet to the ADFGX pairs:\
`helloworld` -> `DD XF AG AG DF XG DF XD AG DA`
2. Step two, write out the letters in rows under the keyword:
```
SWORDFISH
---------
DDXFAGAGD
FXGDFXDAG
DA
```

3. Step three, sort the columns by keyword letter:
```
DFHIORSSW
---------
AGDAXFDGD
FXGDGDFAX
      D A
```
4. Step four, write out the columns in chunks:\
`AF GX DG AD XG FD DFD GA DXA`