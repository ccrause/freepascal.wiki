# Introduction
Intrigued by Dimitrios's question on [heap and stack collision](https://www.mail-archive.com/fpc-devel@lists.freepascal.org/msg37584.html) I decided to run a couple of tests to see how things actually fit together.


# Methodology
Stack checking code is included in a program if the -Ct parameter is passed to the compiler. If support is compiled into the RTL.  By default stack checking support is not compiled into the RTL (or rather some of the variables such as StackBottom defaults to 0) which is equivalent to saying there is no stack limit. Next step, add -SfSTACKCHECK to the #ifdef CPUVR block in /rt/embedded/system.cfg and recompile RTL for avr (I've limited myself to testing only AVR5 subarch, specifically atmega328p)

# Results
The stack length and heap size defaults to the following if no settings are provided by the user:
Default heap size = 128 bytes
Default stack length = 1024 bytes
