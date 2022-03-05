Inspired by [this StackOverflow discussion](https://stackoverflow.com/a/17908514/13781629) I decided to revisit shift operations in FPC.

## 1. Using swap to shift nibbles around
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
This instruction sequence is 2 instructions shorter than the equivalent 4x bit shifts using the _lsr_ instruction.  In general the _swap_ + _andi_ combination can be used to replace any shift sequence of 4 or more bits, e.g. shift right by 6:
```asm
  lds R20, (v)
  swap R20
  andi R20, $0F
  lsr R20
  lsr R20
  sts (r), R20
```
This shift sequence (4 instructions) is shorter than an equivalent 6x _lsr_ instructions.

## 2. Using rotate to move bit from position 7 to position 0
A shortcut for shift by 7 is to use the rotate instruction, e.g.
```Pascal
var r, v: byte;

  r := v shr 7;
```
This can be accomplished by:
```asm
  lds R20, (v)
  lsl R20
  clr R20
  rol R20
  sts (v), R20
```