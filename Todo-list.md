## AVR
* Check if the SP adjustment via SUBI + SBCI in tcgavr.a_adjust_sp (cgcpu.pas) can be reduced to SBIW if 0 > value >= -63 and subarch supports SBIW.
* Look at optimizing the common sequences
```
  ldi ra,lo(...)
  ldi ra+1,hi(...)
  movw rb,ra
  // use rb, rb+1
  // free ra, ra+1
```
and
```
  ldi ra,lo(...)
  ldi ra+1,hi(...)
  mov rb, ra
  mov rb+1,ra+1
  // use rb, rb+1
  // free ra, ra+1
```
and
```
  lds ra,...
  mov rb,ra
  // use rb
  // free ra, ra+1
```
* The more complicated load-modify-store sequence similar to the previous point:
```
  lds ra,...
  mov rb,ra
  // modify rb
  mov ra,rb
  sts ra
  // free ra
```