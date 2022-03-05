## Using swap to shift nibbles around
The _swap_ instruction swaps the low and high nibbles of a byte. In combination with appropriate masking this can serve as a shortcut method to shift four bits by four positions.  Consider the following:
```
var r, v: byte;

  r := v shr 4;
```
This can be accomplished as follows:
```
  lds R20, (v)
  swap R20
  andi R20, $0F
  sts (r), R20
```
This instruction sequence is 2 instructions shorter than the equivalent 4x bit shifts using the _lsr_ instruction.