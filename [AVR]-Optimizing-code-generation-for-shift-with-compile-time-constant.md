## Background
The AVR processor doesn't have a barrel shifter, instead it can only shift a single bit position per clock cycle. Currently the compiler generates a bit shift loop where the loop is executed n times to shift a value by n bits.  The only optimization for the case of shifting a value by a compile time constant is in Tcg.a_op_const_reg_reg where an 8 bit shift of a 16 bit value is converted to copying the low byte of the left operand into the high byte of the result, and setting the low byte of the result to 0.  There is obviously scope for improvement to generate code that is both smaller and execute faster.

## Use byte moves to shift by 8 bits
Consider the general shift code: `  r := v shl n;` with _n_ a compile time constant.
If the shift distance n is a multiple of 8 (i.e. byte size) then the bit shift operation can be converted to a byte move equivalent. The number of bytes to move is `b := n div 8;`  Only the remaining bit shift distance (`b2 := n mod 8;`) is then implemented using the techniques discussed below.  This implies that only shift distances from 1 to 7 needs to be considered further.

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
For some shift amounts it is possible to use different strategies to formulate solutions that are either smaller in size and/or faster to execute than either methods 1 or 2. [Ayke van Laëthem wrote an article](https://aykevl.nl/2021/02/avr-bitshift) listing and explaining shift techniques that can be used on the AVR architecture. These techniques will be summarized below:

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
Using swap & shift:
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
The code size and execution time for each possible shift value n for a 16 bit value for the two options above is listed in the table below.  If the only criterion for selection is generated code size then the following inequality can be used to select the most compact code generator for specific values of n:  
`s1 < s2`  
`5 + sizeof(v) - (n div 8) < b2*(sizeof(v) - b)`  **[1]**

The generated code sizes for different shift values _n_ are shown below.  Note that the smallest generated code size for each value of n is highlighted in bold.  Inequality **[1]** is proposed to select the smallest code size if compiler optimization option -Os is selected.  

|	Shift - n	|	Code size - s1	|	Code size - s2
|	:---:	|	:---:	|	:---:
|	1	|	5	|	**2**
|	2	|	5	|	**4**
|	3	|	**5**	|	6
|	4	|	**5**	|	8
|	5	|	**5**	|	10
|	6	|	**5**	|	12
|	7	|	**5**	|	14
|	8	|	\*	|	\*
|	9	|	4	|	**1**
|	10	|	4	|	**2**
|	11	|	4	|	**3**
|	12	|	4	|	**4**
|	13	|	**4**	|	5
|	14	|	**4**	|	6
|	15	|	**4**	|	7
 
The AVR8 architecture is not sophisticated, hence loop unrolling need only be considered as a trade-off between  code size and speed of execution. A tentative proposal is to allow loop unrolling even if the generated code size is larger than the equivalent loop based code if the speed-up satisfies:  
(s2 - s1) < t1/t2  **[2]**  
The execution cycles for different shift values _n_ are shown below. The execution cycles satisfying the inequality **[2]** are highlighted in bold. Inequality **[2]** is proposed to select the "best" code if compiler optimization option -Os is _not_ selected.

|	Shift – n	|	Execution cycles – t1	|	Execution cycles – t2
|	:---:	|	:---:	|	:---:
|	1	|	5	|	**2**
|	2	|	10	|	**4**
|	3	|	15	|	**6**
|	4	|	**20**	|	8
|	5	|	**25**	|	10
|	6	|	**30**	|	12
|	7	|	**35**	|	14
|	8	|	\*	|	\*
|	9	|	4	|	**1**
|	10	|	8	|	**2**
|	11	|	12	|	**3**
|	12	|	16	|	**4**
|	13	|	20	|	**5**
|	14	|	24	|	**6**
|	15	|	28	|	**7**

