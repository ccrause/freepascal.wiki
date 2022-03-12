## Background
The AVR processor doesn't have a barrel shifter, instead it has bit shift instructions that can only shift a single bit position per clock cycle. Currently shifts by compile time constants are implemented as either a shift loop, or by unrolling the shift loop into a sequence of shift instructions. These options will be discussed below as case 1 and case 2 respectively. A 3rd case highlights a few alternatives to using the conventional shift instructions that can lead to further potential improvements in code size and execution speed.

## Use byte moves to shift by 8 bits
Consider the general shift code: `  r := v shl n;` with _n_ a compile time constant.
If the shift distance n is a multiple of 8 (i.e. byte size) then the bit shift operation can be converted to a byte move equivalent. The number of bytes to move is `b := n div 8;`  Only the remaining bit shift distance (`b2 := n mod 8;`) is then implemented using the techniques discussed below.  This implies that only shift distances from 1 to 7 needs to be considered in more detail.

## Case 1 - Bit shift in loop
Consider the following example code for shifting in Pascal, here _n_ is used to denote a compile time constant:
```pascal
var r, v: word;

  r := v shl n;
```

The following instructions represent the generic algorithm for shifting 16 bit value:
```asm
  lds R20, (v)
  lds R21, (v+1)
  ldi R18, n
  tst R18
  breq l2
l1:
  lsl R20
  rol R21
  dec R18
  brne l1  
l2:
  sts (r), R20
  sts (r+1), R21
```

If the shift distance n is a multiple of 8 (i.e. byte size) then the bit shift operation can be converted to a byte move equivalent.  The remaining bit shift portion is `n mod 8` positions are then shifted by the previous loop.  Note that since the shift value is known at compile time the compiler can omit the test for zero in the generated instructions, since the whole loop can be omitted by the compiler if that is the case. Example:
```pascal
  r := v shl 15;
```
This can be converted to the following byte move sequence:
```asm
  lds R20, (v)
  lds R21, (v+1)
  ldi R18, 7 // 15 mod 8
l1:
  lsl R20
  dec R18
  brne l1  
  sts (r), R1  // R1 normally contains 0
  sts (r+1), R20
```
The code size for this (words, excluding memory access) can be expressed as:  
`s1 = 3 + sizeof(v) - b`  
The execution cycles (excluding memory access) can be expressed as:  
`t1 = b2*(sizeof(v) - b + 3)`

## Case 2 - Shift loop unrolling
Unrolling the shift loop above eliminates the loop management overhead, so at low shift values this can generate more compact code.  Example:
```pascal
  r := v shl 9;
```
Can be transformed to the following instructions which is shorter than the loop version:
```asm
  lds R20, addr(v)
  lds R21, addr(v)+1
  lsl R20
  sts addr(r), R1
  sts addr(r)+1, R20
```
The code size for this (in words, excluding memory access) can be expressed as:  
`s2 = b2*(sizeof(v) - b)`  
The execution cycles (excluding memory access) can be expressed as:  
`t2 = s2`  

## Case 3 - compact alternatives to certain shift operations
For some shift amounts it is possible to use different strategies to formulate solutions that are either smaller in size and/or faster to execute than either methods 1 or 2. [Ayke van Laëthem wrote an article](https://aykevl.nl/2021/02/avr-bitshift) listing and explaining shift techniques that can be used on the AVR architecture. These techniques will be summarized below.  

Note that these alternative options do not involve branching, hence the execution time is proportional to the generated code size:
`t3 = s3`

### Shift by 4 using swap instruction
The _swap_ instruction swaps the low and high nibbles of a byte. In combination with appropriate masking this can serve as a shortcut method to shift four bits by four positions.  Consider the following:
```Pascal
var r, v: byte;

  r := v shr 4;
```
This can be accomplished as follows:
```asm
  lds R20, (v)
  swap R20
  andi R20, $0F
  sts (r), R20
```
Word sized example
```Pascal
var r, v: word;

  r := v shr 4;
```
```asm
  lds R20, (v)
  lds R21, (v+1)
  swap R20
  andi R20, $0F
  swap R21
  eor R20, R21
  andi R21, $0F
  eor R20, R21
  sts (r), R20
  sts (r+1), R21
```
In general the size of shifting by 4 is given by  
`s3 = 4*(sizeof(v) - b) - 2`  

#### Shift by 5
This can be done as a shift by 4 + another 1 bit shift, e.g.
```Pascal
var r, v: byte;

  r := v shr 5;
```
Implemented as:
```asm
  lds R20, (v)
  swap R20
  andi R20, $0F
  shr R20
  sts (r), R20
```
Word sized example
```Pascal
var r, v: word;

  r := v shr 4;
```
Implemented as:
```asm
  lds R20, (v)
  lds R21, (v+1)
  swap R20
  andi R20, $0F
  swap R21
  eor R20, R21
  andi R21, $0F
  eor R20, R21
  lsr R21
  ror R20
  sts (r), R20
  sts (r+1), R21
```
In general the size of shifting by 5 is given by  
`s3 = 5*(sizeof(v) - b) - 2`  

#### Shift by 6
This can be done as an opposite direction shift, with some register moves, e.g.
```Pascal
var r, v: byte;

  r := v shr 6;
```
Using shift to left (opposite direction):
```asm
  lds R20, (v)
  rol R20
  rol R20
  rol R20
  andi R20, $03
  sts (r), R20
```
Word sized example
```Pascal
var r, v: word;

  r := v shr 6;
```
Implemented as:
```asm
  lds R20, (v)
  lds R21, (v+1)
  clr R0
  rol R20
  rol R21
  rol R0
  rol R20
  rol R21
  rol R0
  mov R20, R21
  mov R21, R0
  sts (r), R20
  sts (r+1), R21
```
Note that the last move sequences could potentially be optimized out. The size of this shift by 6 version for an 8 bit value is:
`s3 = 3`  
In general the size of shifting by 6 of a multi-byte value is given by  
`s3 = 3 + 2*(sizeof(v) - b)`  

#### Shift by 7
This can be done as an opposite direction shift, with some register moves, e.g.
```Pascal
var r, v: byte;

  r := v shr 7;
```
Using shift to left:
```asm
  lds R20, (v)
  rol R20
  clr R20
  rol R20
  sts (r), R20
```
Word sized example
```Pascal
var r, v: word;

  r := v shr 7;
```
```asm
  lds R20, (v)
  lds R21, (v+1)
  clr R0
  rol R20
  rol R21
  rol R0
  mov R20, R21
  mov R21, R0
  sts (r), R20
  sts (r+1), R21
```
Note that the last move sequences could potentially be optimized out. In general the size of shifting by 7 of a multi-byte value is given by  
`s3 = 1 + 2*(sizeof(v)-b)`  

### How to select "best" code algorithm
The code size (s) and execution time (t) for each case discussed above for all shift distances of 1 to 7 is listed in the table below.
| Shift - n | Bytes - b | | s1 | s2 | s3 | | t1 | t2 | t3
| :---: | :---: | --- | :---: | :---: | :---:  |---| :---: | :---: | :---:
| 1 | 1 | | 4 | **[1]** | - | | 4 | **<1>** | -
| 2 | 1 | | 4 | **[2]** | - | | 8 | **<2>** | -
| 3 | 1 | | 4 | **[3]** | - | | 12 | **<3>** | -
| 4 | 1 | | 4 | 4 | **[2]** | | 16 | 4 | **<2>**
| 5 | 1 | | 4 | 5 | **[3]** | | 20 | 5 | **<3>**
| 6 | 1 | | 4 | 6 | **[3]** | | 24 | 6 | **<3>**
| 7 | 1 | | 4 | 7 | **[3]** | | 28 | 7 | **<3>**
| 1 | 2 | | 5 | **[2]** | - | | 4 | **<2>** | -
| 2 | 2 | | 5 | **[4]** | - | | 10 | **<4>** | -
| 3 | 2 | | **[5]** | 6 | - | | 15 | **<6>** | -
| 4 | 2 | | **[5]** | 8 | 6 | | 20 | 8 | **<6>**
| 5 | 2 | | **[5]** | 10 | 8 | | 25 | 10 | **<8>**
| 6 | 2 | | **[5]** | 12 | 9 | | 30 | 12 | **<9>**
| 7 | 2 | | **[5]** | 14 | 5 | | 35 | 14 | **<5>**
| 1 | 3 | | 6 | **[3]** | - | | 4 | **<3>** | -
| 2 | 3 | | 6 | **[6]** | - | | 12 | **<6>** | -
| 3 | 3 | | **[6]** | 9 | - | | 18 | **<9>** | -
| 4 | 3 | | **[6]** | 12 | 10 | | 24 | 12 | **<10>**
| 5 | 3 | | **[6]** | 15 | 13 | | 30 | 15 | **<13>**
| 6 | 3 | | **[6]** | 18 | 11 | | 36 | 18 | **<11>**
| 7 | 3 | | **[6]** | 21 | 7 | | 42 | 21 | **<7>**
| 1 | 4 | | 7 | **[4]** | - | | 4 | **<4>** | -
| 2 | 4 | | **[7]** | 8 | - | | 14 | **<8>** | -
| 3 | 4 | | **[7]** | 12 | - | | 21 | **<12>** | -
| 4 | 4 | | **[7]** | 16 | 14 | | 28 | 16 | **<14>**
| 5 | 4 | | **[7]** | 20 | 18 | | 35 | 20 | **<18>**
| 6 | 4 | | **[7]** | 24 | 13 | | 42 | 24 | **<13>**
| 7 | 4 | | **[7]** | 28 | 9 | | 49 | 28 | **<9>**

Looking at the code sizes for the different cases the following can be seen:
* The minimum code size for shifts of 1 byte in size is either case 2 (n = 1..3) or case 3 (n=4..7).
* For shifts over multiple bytes case 1 gives the smallest code size if the following relationship is true: `(sizeof(v)-b)*(b2-1) > 3`, else use case 2.  

Looking at code execution time shows that case 1 is never the best option, either use case 2 (n=1..3) or case 3 (n=4..7).