# Bit Coding


## Bit shifting
Well, it is a feature, but why would you want to use this? Don’t! Unless is an embedded system and you know it as the palm of your hand. Now, check the palm of your hand. 


var | int | hex | bit
----|-----|-----|-----
a = 12;    | 12 | C  | 00001100
b= a << 3; | 96 | 60 | 01100000
b= a >> 2; | 3  | 3  | 00000011


## Masks
To extract binary information you can use masks.

var | bit | result | Explanation
----|-----|--------|-------------
`x & MASK`  | `1011 & 1100`  | 1000 | Passes where 1 in mask
`x \| MASK` | `1011 \| 1100` | 1111 | Sets where 1 in mask
`x ^ MASK`  | `1011 ^ 1100`  | 0111 | Inverts where 1 in mask (encryption key)
