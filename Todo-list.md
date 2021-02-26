## AVR
* Check if the SP adjustment via SUBI + SBCI in tcgavr.a_adjust_sp (cgcpu.pas) can be reduced to SBIW if 0 > value >= -63 and subarch supports SBIW.
