Inspired by [this StackOverflow discussion](https://stackoverflow.com/a/17908514/13781629) I decided to revisit shift operations in FPC.

## 1. Shift by 4 using swap instruction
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
s3 = 2 + 4*(sizeof(v) - 1)

## 2. Shift by 5
This can be done as a shift by 4 + another shift, e.g.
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
s3 = 5*sizeof(v) - 2
