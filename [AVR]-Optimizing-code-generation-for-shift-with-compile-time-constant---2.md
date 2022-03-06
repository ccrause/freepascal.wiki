Inspired by [this StackOverflow discussion](https://stackoverflow.com/a/17908514/13781629) and [this discussion by Ayke van Laëthem](https://aykevl.nl/2021/02/avr-bitshift) I decided to revisit shift operations in FPC.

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


## 3. Shift by 6
This can be done as an opposite direction shift, with some register moves, e.g.
```Pascal
var r, v: byte;

  r := v shr 6;
```
Using shift to left:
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
The size of shifting by 6 for an 8 bit value is:
s3 = 4
In general the size of shifting by 6 of a multi-byte value is given by
s3 = 1 + 2*sizeof(v) + 2 + sizeof(v)
Note that the last move sequences could potentially be optimized out.

## 4. Shift by 7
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
The size of shifting by 6 for an 8 bit value is:
s3 = 4
In general the size of shifting by 6 of a multi-byte value is given by
s3 = 1 + sizeof(v) + 2 + sizeof(v)
Note that the last move sequences could potentially be optimized out.
