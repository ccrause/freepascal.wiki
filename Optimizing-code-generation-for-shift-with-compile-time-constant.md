## Background
The AVR processor doesn't have a barrel shifter, instead it can only shift a single bit position per clock cycle. Currently the compiler generates a bit shift loop where the loop is executed n times to push a value by n bits.  The only optimization for the case of shifting a value by a compile time constant is in Tcg.a_op_const_reg_reg where an 8 bit shift of a 16 bit value is converted to copying the low byte of the left operand into the high byte of the result, and setting the low byte of the result to 0.  There is obviously scope for improvement to generate code that is both smaller and execute faster.

## General transformation for shift operations
Consider the following example code for shifting in Pascal, here x is used to denote a compile time constant:
```
var r, v: word;

  r := v shl x;
```

The following instructions represent the generic algorithm for shifting:
``` // load value into registers
  lds R20, addr(v)
  lds R21, addr(v)+1
  // Load number of bits to shift by
  ldi R18, x // x is a compile time constant
  // If shift by 0, jump to end of shift loop
  tst R18
  breq l2
l1:
  lsl R20
  rol R21
  dec R18
  brne l1   // until R16 = 0
l2: // store result
  sts addr(r), R20
  sts addr(r)+1, R21
```
### Improvement 1
If the shift distance x is a multiple of 8 (i.e. byte size) then the bit shift operation can be converted to a byte move equivalent.  Example:
```
  r := v shl 8;
```
This can be converted to the following byte move sequence:
```
  // load value into registers
  lds R20, addr(v)
  lds R21, addr(v)+1
  // set hi8(r) = lo8(v)
  mov R21, R20
  // set lo8(r) = 0
  ldi R20, 0
  sts addr(r), R20
  sts addr(r)+1, R21
```

### Improvement 2
The generic loop requires 7 instructions (for 16 bit operands) in addition to the load/save instructions.  In general a single shift (no loop overhead) takes two instructions (shl + rol), unrolling the shift loop makes sense if the bit shift distance is less than 4.  Example:
```
  r := v shl 2;
```
Can be transformed to the following instructions which is shorter than the loop version:
``` // load value into registers
  lds R20, addr(v)
  lds R21, addr(v)+1
  lsl R20
  rol R21
  lsl R20
  rol R21
  sts addr(r), R20
  sts addr(r)+1, R21
```
Another advantage is the elimination of a register for storing the shift counter.

### Improvement 3
Combine improvements 1 & 2, for example when the shift value is larger than 8:
```
  r := v shl 9;
```
Can be transformed to the following instructions which is shorter than the loop version:
``` // load value into registers
  lds R20, addr(v)
  lds R21, addr(v)+1
  // set hi8(r) = lo8(v)
  mov R21, R20
  // set lo8(r) = 0
  ldi R20, 0  
  // Now shift by 1 bit position
  lsl R20
  rol R21
  sts addr(r), R20
  sts addr(r)+1, R21
```
The result is 4 instructions with no loop and no loop counter register, an obvious saving both in generated code size and execution speed.