## Background
The AVR processor doesn't have a barrel shifter, instead it can only shift a single bit position per clock cycle. Currently the compiler generates a bit shift loop where the loop is executed n times to push a value by n bits.  The only optimization for the case of shifting a value by a compile time constant is in Tcg.a_op_const_reg_reg where an 8 bit shift of a 16 bit value is converted to copying the low byte of the left operand into the high byte of the result, and setting the low byte of the result to 0.  There is obviously scope for improvement to generate code that is both smaller and execute faster.

## General transformation for shift operations
Consider the following example code for shifting in Pascal, here x is used to denote a compile time constant:
```
var r, v: word;

  r := v shl x;
```

The following instructions represent the generic algorithm for shifting 16 bit value:
```
  lds R20, (v)
  lds R21, (v+1)
  ldi R18, x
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
### Improvement 1 - byte move with bit loop
If the shift distance x is a multiple of 8 (i.e. byte size) then the bit shift operation can be converted to a byte move equivalent.  The remaining bit shift portion is `x mod 8` positions are then shifted by the previous loop.  Note that since the shift value is known at compile time, so the compiler can omit the test for zero and jmp, since the whole loop can be omitted by the compiler if that is the case. Example:
```
  r := v shl 15;
```
This can be converted to the following byte move sequence:
```
  lds R20, (v)
  lds R21, (v+1)
  ldi R18, 7 // 15 mod 8
l1:
  lsl R20
  dec R18
  brne l1  
  sts (r), R0
  sts (r+1), R20
```
The code size for this (excluding memory access) can be expressed as s1 = 5 + sizeof(v) - (x mod 8).
The execution cycles (excluding memory access) can be expressed as t1 = 4*(sizeof(v) - (x mod 8) + 2)

### Improvement 2 - Byte move with shift loop unrolling
Unrolling the shift loop above eliminates the loop management overhead, so at low shift values this can generate more compact code.  Example:
```
  r := v shl 9;
```
Can be transformed to the following instructions which is shorter than the loop version:
``` // load value into registers
  lds R20, addr(v)
  lds R21, addr(v)+1
  lsl R20
  sts addr(r), R1
  sts addr(r)+1, R20
```
The code size for this (excluding memory access) can be expressed as (x mod 8)*(sizeof(v) - (x mod 8)).
The execution cycles (excluding memory access) can be expressed as s2 = 4*(sizeof(v) - (x mod 8) + 2)


### How to select "best" code algorithm
