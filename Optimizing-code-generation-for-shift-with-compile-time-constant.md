### Background
The AVR processor doesn't have a barrel shifter, instead it can only shift a single bit position per clock cycle. Currently the compiler generates a bit shift loop where the loop is executed n times to push a value by n bits.  The only optimization for the case of shifting a value by a compile time constant is in Tcg.a_op_const_reg_reg where an 8 bit shift of a 16 bit value is converted to copying the low byte of the left operand into the high byte of the result, and setting the low byte of the result to 0.  There is obviously scope for improvement to generate code that is both smaller and execute faster.

### General transformation for shift operations
Consider the following example code for shifting in Pascal, here x is used to denote a compile time constant:
```
var r, v: word;

  r := v shl x;
```

The following instructions represent the generic algorithm for shifting:
``` // load value into registers - pseudocode
  lds R20, addr(v)
  lds R21, addr(v)+1
  ldi R18, x // x is a compile time constant
  tst R18
  breq l2
l1:
  lsl R20
  rol R21
  dec R18
  brne l1   // until R16 = 0
l2:
  sts addr(r), R20
  sts addr(r)+1, R21
```
I would like to extend this type of optimization to cover more cases - the obvious extension is to convert all shifts by 8 bit multiples by corresponding byte moves. A more general approach is to convert all 8 bit multiples as byte moves, then just do the last few bit shifts (if any) either as an unrolled loop (e.g. as implemented in tcgavr.a_op_const_reg_internal) or by generating the conventional shift loop (as implemented in tcgavr.a_op_reg_reg_internal). At the moment I've implemented the this logic in tcgavr.a_op_const_reg_reg.