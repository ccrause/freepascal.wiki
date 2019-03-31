# Introduction
Intrigued by Dimitrios's question on [heap and stack collision](https://www.mail-archive.com/fpc-devel@lists.freepascal.org/msg37584.html) I decided to run a couple of tests to see how things actually fit together.


# Methodology
Stack checking code is included in a program if the -Ct parameter is passed to the compiler. If support is compiled into the RTL.  By default stack checking support is not compiled into the RTL (or rather some of the variables such as _StackBottom_ defaults to 0) which is equivalent to saying there is no stack limit. To enable RTL stack checking support add _-SfSTACKCHECK_ to the _#ifdef CPUVR_ block in /rt/embedded/system.cfg and recompile RTL for avr (I've limited myself to testing only AVR5 subarch, specifically atmega328p).


For convenience I'll use [simavr](https://github.com/buserror/simavr) to simulate code execution.  An added convenience is that simavr has build-in functionality to dump data sent to UART (e.g. _UDR0_) directly to console.  This makes it easy to write feedback.  I am also using Lazarus to interface to simavr via gdb.  Records with the mcu name and frequency defined in [simavr.pas](https://github.com/ccrause/fpc-avr/blob/master/src/library/simavr.pas) are used to embed this information in the compiled .elf file.


# Empty program
Well, virtually empty:
```pascal
program simple;
uses
  intrinsics, // for avr_sleep, used to exit simavr
  simavrinfo, // MCU name and frequency
  heapmgr; // the heap manager...
begin
  avr_sleep;
end.
```
Compiling this code with -Ct and without specifying stack or heap sizes using FPC 3.3.1 (rev. 41802) and listing the SRAM symbols (`readelf -s simple.elf | grep 0800`):

| Offset | Size | Bind | Name | 
| --- | --- | --- | --- |
| 0x800100 | 0 | GLOBAL | __data_start | 
| 0x800100 | 2 | GLOBAL | __heapsize | 
| 0x800102 | 2 | GLOBAL | TC_sSYSTEM_ss_ERRORADDR | 
| 0x800104 | 2 | GLOBAL | TC_sSYSTEM_ss_ERRORCODE | 
| 0x800106 | 1 | GLOBAL | TC_sSYSTEM_ss_STACKERROR | 
| 0x800107 | 2 | GLOBAL | TC_sSYSTEM_ss_ERRORPROC | 
| 0x800109 | 2 | GLOBAL | TC_sSYSTEM_ss_EXCEPTPROC | 
| 0x80010b | 2 | GLOBAL | TC_sSYSTEM_ss_RAISEPROC | 
| 0x80010d | 4 | GLOBAL | TC_sSYSTEM_ss_RAISEMAXFRA | 
| 0x800111 | 2 | GLOBAL | FPC_ERRORBASE | 
| 0x800113 | 24 | GLOBAL | FPC_SYSTEM_MEMORYMANAGER | 
| 0x80012b | 2 | LOCAL | TC_sHEAPMGR_ss_BLOCKS | 
| 0x80012d | 24 | LOCAL | TC_sHEAPMGR_ss_MYMEMORYMA | 
| 0x800146 | 0 | GLOBAL | __data_end | 
| 0x800146 | 0 | GLOBAL | _edata | 
| 0x800146 | 0 | GLOBAL | __bss_start | 
| 0x800146 | 128 | GLOBAL | __fpc_initialheap | 
| 0x8001c6 | 4 | GLOBAL | operatingsystem_result | 
| 0x8001ca | 2 | GLOBAL | U_sSYSTEM_ss_STACKBOTTOM | 
| 0x8001cc | 2 | GLOBAL | U_sSYSTEM_ss_STACKLENGTH | 
| 0x8001ce | 1 | GLOBAL | U_sSYSTEM_ss_RETURNNILIFG | 
| 0x8001cf | 2 | LOCAL | U_sSYSTEM_ss_EXCEPTADDRST | 
| 0x8001d1 | 2 | LOCAL | U_sSYSTEM_ss_EXCEPTOBJECT | 
| 0x8001d3 | 2 | LOCAL | U_sSYSTEM_ss_EXCEPTTRYLEV | 
| 0x8001d5 | 0 | GLOBAL | __bss_end | 
| 0x8001d5 | 0 | GLOBAL | _end | 

Some observation: 
1. The heap (___fpc_initialheap_) is inside the .bss section, unlike [avr-libc](https://www.nongnu.org/avr-libc/user-manual/malloc.html) which typically places the heap after the .bss section.
2. There is data stored after the heap.
3. The AVR stack starts at top of SRAM and grows down.  Stack checking needs to ensure that the stack doesn't overwrite any data, for this memory layout that means the stack should stay above ___bss_end_

# Simple memory information
Below a program that loads some of the information identified above and display this by sending characters to _UDR0_.  This will then get printed by simavr.  Note that I omitted simple initialization of the UART peripheral because my intention is to run this in a simulator only. Again stack and heap sizes are not specified.
```pascal
program simple;
uses
  intrinsics, simavrinfo, heapmgr;
var
  bss_end: pointer external name '__bss_end';
  myinitialheap : record end; external name '__fpc_initialheap';
  myheapsize : PtrInt; external name '__heapsize';
  mystacktop: pointer external name '_stack_top';
  mystacklen: SizeUInt external name '__stklen';

procedure printChar(const c: char); inline;
begin
  UDR0 := byte(c);
end;

procedure printStr(const s: shortstring);
var
  c: char;
begin
  for c in s do
    printChar(c);
end;

procedure printByteAsHex(const b: byte);
var
  n: byte;
  c: char;
begin
  n := b shr 4;
  if n < 10 then
    c := chr($30 + n)
  else
    c := chr(ord('A') + (n - 10));
  printChar(c);
  n := b and $0F;
  if n < 10 then
    c := chr($30 + n)
  else
    c:= chr(ord('A') + (n - 10));
  printChar(c);
end;

procedure printWordAsHex(const w:word);
begin
  printByteAsHex(w shr 8);
  printByteAsHex(byte(w));
end;

procedure reportMemStats;
begin
  printStr('Heap start: 0x');
  printWordAsHex(word(@myinitialheap));
  printChar(#10);
  printStr('Heap size: 0x');
  printWordAsHex(word(myheapsize));
  printChar(#10);
  printStr('Heap end: 0x');
  printWordAsHex(word(@myinitialheap) + word(myheapsize));
  printChar(#10);
  printStr('__bss_end: 0x');
  printWordAsHex(word(@bss_end));
  printChar(#10);
  printStr('StackBottom: 0x');
  printWordAsHex(word(StackBottom));
  printChar(#10);
  printStr('Stack max length: 0x');
  printWordAsHex(word(mystacklen));
  printChar(#10);
  printStr('Stack top: 0x');
  printWordAsHex(word(@mystacktop));
  printChar(#10);

  if (word(StackBottom) < word(@bss_end)) then
    printStr('Overlap between StackBottom and .bss detected'#10);
end;

begin
  reportMemStats;
  avr_sleep;
end.
```

Output:
```
Heap start: 0x01EA.
Heap size: 0x0080.
Heap end: 0x026A.
__bss_end: 0x0279.
StackBottom: 0x0000.
Stack max length: 0x0400.
Stack top: 0x08FF.
Overlap between StackBottom and .bss detected.
```
_StackBottom_ defaults to 0 if the RTL was compiled without _-SfSTACKCHECK_. Recompile RTL after adding _-SfSTACKCHECK_ to /rtl/embedded/system.cfg in the CPUAVR define block (and optionally specify _OPT=-g -gw3_ when building the RTL using make to add debug info for stepping through the RTL code).  Recompile simple.lpr (with _-Ct_) and run through simavr - no output. Stepping through the code in Lazarus shows that a stack error is generated by the initialize code in heapmgr.pp.  Switch off stack checking, recompile and run still gives the same error.  The reason for this is that heapmgr.pp gets compiled when the RTL is build.  If _-SfSTACKCHECK_ is specified then stack checking is added to all calls in the RTL (I didn't confirm this but it seems reasonable to assume).  So the stack error originates from inside the RTL... Digging through the RTL reveals: 
```pascal
procedure fpc_stackcheck(stack_size:SizeUInt);[public,alias:'FPC_STACKCHECK']; compilerproc;
var
  c : Pointer;
begin
  { Avoid recursive calls when called from the exit routines }
  if StackError then
   exit;
  { don't use sack_size, since the stack pointer has already been
    decreased when this routine is called
  }
  c := Sptr - STACK_MARGIN;
  if (c <= StackBottom) then
   begin
     StackError:=true;
     HandleError(202);
   end;
end;
```
_fpc_stackcheck_ get inserted at the start of function/procedure calls to check whether the current stack pointer is above the predefined stack bottom (variable _StackBottom_).  The current stack pointer should be returned by function _Sptr_, an architecture dependent function, for AVR defined in /rt/avr/avr.inc.  Surprisingly, this is an empty function:
```pascal
{$define FPC_SYSTEM_HAS_SPTR}
Function Sptr : pointer;assembler;
  asm
  end;
```
_STACK_MARGIN_ is defined as a constant with value of 16384 in system.inc., _StackBottom_ is calculated  as (after expanding the intermediate calculations):
```pascal
// /rtl/embedded/system.pp
  initialstkptr : Pointer; // external name '__stkptr';

// /rtl/embedded/system.inc 
  initialstklen : SizeUint{$ifndef FPC_HAS_INDIRECT_ENTRY_INFORMATION}; external name '__stklen';{$else} = 0;{$endif}

  StackBottom := initialstkptr - initialstklen;
```
_initialstklen_ is mapped to an external symbol (for embedded it is emitted in /compiler/ngenutil.pas). Let's see if there are new symbols in SRAM after enabling stack checking:

| Offset | Size | Bind | Name | 
| --- | --- | --- | --- |
| 0x800100 | 0 | SECTION | __data_start | 
| 0x800100 | 0 | NOTYPE | __data_start | 
| 0x800100 | 2 | NOTYPE | __stklen | 
| 0x800102 | 2 | NOTYPE | __heapsize | 
| 0x800104 | 2 | NOTYPE | TC_sSYSTEM_ss_ERRORADDR | 
| 0x800106 | 2 | NOTYPE | TC_sSYSTEM_ss_ERRORCODE | 
| 0x800108 | 1 | NOTYPE | TC_sSYSTEM_ss_STACKERROR | 
| 0x800109 | 2 | NOTYPE | TC_sSYSTEM_ss_ERRORPROC | 
| 0x80010b | 2 | NOTYPE | TC_sSYSTEM_ss_EXCEPTPROC | 
| 0x80010d | 2 | NOTYPE | TC_sSYSTEM_ss_RAISEPROC | 
| 0x80010f | 4 | NOTYPE | TC_sSYSTEM_ss_RAISEMAXFRA | 
| 0x800113 | 2 | NOTYPE | FPC_ERRORBASE | 
| 0x800115 | 24 | NOTYPE | FPC_SYSTEM_MEMORYMANAGER | 
| 0x80012d | 2 | NOTYPE | TC_sHEAPMGR_ss_BLOCKS | 
| 0x80012f | 24 | NOTYPE | TC_sHEAPMGR_ss_MYMEMORYMA | 
| 0x800147 | 16 | NOTYPE | _sSIMPLEs_Ld1 | 
| 0x800157 | 14 | NOTYPE | _sSIMPLEs_Ld2 | 
| 0x800165 | 15 | NOTYPE | _sSIMPLEs_Ld3 | 
| 0x800174 | 17 | NOTYPE | _sSIMPLEs_Ld4 | 
| 0x800185 | 48 | NOTYPE | _sSIMPLEs_Ld5 | 
| 0x8001b6 | 0 | SECTION | __heapsize | 
| 0x8001b6 | 128 | NOTYPE | __fpc_initialheap | 
| 0x8001b6 | 0 | NOTYPE | __data_end | 
| 0x8001b6 | 0 | NOTYPE | __bss_start | 
| 0x8001b6 | 0 | NOTYPE | _edata | 
| 0x800236 | 4 | NOTYPE | operatingsystem_result | 

No __stklen_ evident.  Searching through all symbols for _stk_ or _stack_ revealed __stack_top_ with an offset of 0x8FF, which is exactly the end of the SRAM map (well, minus the 0x80000 to indicate it is located in SRAM) and the start of the stack. So far the following issues were identified:
* Function _Sptr_ is empty so doesn't actually return the current stack pointer.
* Correct calculation of _StackBottom_ requires that _initialstkptr_ point to the top of the stack but instead gets initialized to nil.
* The constant _STACK_MARGIN_ is too large in comparison to typical AVR controller memory sizes (0 - 8 KiB) to be practical.  The issues related to choosing a fixed value for this margin is discussed further down.

I made the following changes to the RTL to try and fix these issues:
```diff
--- a/rtl/embedded/system.pp
+++ b/rtl/embedded/system.pp
@@ -277,7 +277,10 @@ begin
 end;
 
 var
-  initialstkptr : Pointer; // external name '__stkptr';
+  initialstkptr : Pointer
+    {$ifdef CPUAVR} external name '_stack_top'
+    {$else} Pointer// __stkptr'
+    {$endif};
 {$endif FPC_HAS_FEATURE_STACKCHECK}
 
 begin
@@ -294,7 +297,7 @@ begin
 
 {$ifdef FPC_HAS_FEATURE_STACKCHECK}
   StackLength := CheckInitialStkLen(initialStkLen);
-  StackBottom := initialstkptr - StackLength;
+  StackBottom := {$ifdef CPUAVR}@{$endif}initialstkptr - StackLength;
 {$endif FPC_HAS_FEATURE_STACKCHECK}

--- a/rtl/inc/system.inc
+++ b/rtl/inc/system.inc
@@ -44,7 +44,7 @@ type
 {$endif FPC_HAS_FEATURE_TEXTIO}
 
 const
-  STACK_MARGIN = 16384;    { Stack size margin for stack checking }
+  STACK_MARGIN = {$ifdef CPUAVR}32{$else}16384{$endif};    { Stack size margin for stack checking }
 { Random / Randomize constants }

--- a/rtl/avr/avr.inc
+++ b/rtl/avr/avr.inc
@@ -98,6 +98,8 @@ function get_caller_frame(framebp:pointer;addr:pointer=nil):pointer;assembler;
 {$define FPC_SYSTEM_HAS_SPTR}
 Function Sptr : pointer;assembler;
   asm
+    in r24, 0x3d
+    in r25, 0x3e
   end;
```

Running program _simple_ through simavr again now produces the following results:
```
Heap start: 0x01EA.
Heap size: 0x0080.
Heap end: 0x026A.
__bss_end: 0x0279.
StackBottom: 0x04FF.
Stack max length: 0x0400.
Stack top: 0x08FF.
```
Everything as expected. Now lets grow the heap and stack to reduce the buffer between the two regions and see if everything still works.  First grow heap to maximum size (stack bottom - __bss_end + 0x80) = 0x306.  Recompile with -Ch774:
```
Heap start: 0x01EA.
Heap size: 0x0306.
Heap end: 0x04F0.
__bss_end: 0x04FF.
StackBottom: 0x04FF.
Stack max length: 0x0400.
Stack top: 0x08FF.
```
But what if one doesn't require a massive stack?  A few non-recursive function/procedure calls without strings or other large local variables doesn't need much.  Unfortunately (for embedded controllers with little memory) the stack length can only be specified in 1 KiB multiples.  So heap safeguarding using stack checking would be very awkward.  Although _STACK_MARGIN_ would allow for a buffer between the actual stack end and heap data, it is a compile time constant so its value cannot be adjusted for arbitrary scenarios.

The stack length and heap size defaults to the following if no settings are provided by the user:  
Default heap size = 128 bytes  
Default stack length = 1024 bytes  

# Musings
## _fpc_stackcheck_ optimization?
```
  c := Sptr - STACK_MARGIN;
  if (c <= StackBottom) then
```

In the current implementation above (for AVR specifically) note that _STACK_MARGIN_ and _StackBottom_ are runtime constants.  Adding _StackMargin_ to _StackBottom_ at initialization time (`StackBottom := {$ifdef CPUAVR}@{$endif}initialstkptr - StackLength + STACK_MARGIN;`) would allow the above two lines to collapse into `if (Sptr <= StackBottom) then`. 

## _fpc_stackcheck_ insertion point
Currently _fpc_stackcheck_ is insert just after the the stack of a new function/procedure has been constructed.  If an actual stack collision could happen, data would be lost by the time the collision is detected. If _fpc_stackcheck_ is inserted before the prologue and the stack size of the function/procedure is available then a preventative check can be done.

## Estimating suggested value for _STACK_MARGIN_
An interrupt can occur at virtually any time.  The stack frame of an interrupt handler could therefore be created right after _fpc_stackcheck_, hence the use of a _STACK_MARGIN_ in _fpc_stackcheck_.  In the current compiler insertion point this margin needs to allow (if no further code flow analysis is available) for the stack frames of both the largest callable function/procedure and interrupt handler.

If the stack checking is done before the prologue, then only the size of the current to be created stack and the largest interrupt handler stack need to be available to determine whether there is a risk of stack collision.

To form an estimate, consider the following cases:
1. Empty interrupt handler with nostackframe (thus assembler) and with/without stack checking - interrupt pushes PC (2 bytes) + r0, r1 & SREG = 5 bytes of stack.
2. Empty interrupt handler with stack checking (-O1, -O2, -O3) = 2 (SP) + 15 = 17 bytes

One could potentially reduce stack space usage for "simple" interrupt routines by disabling stack checking explicitly using `{$S-}`.

A general estimate for function/procedure stack requirements is next to impossible because local variables declared as shortstring or any other array type will end up on the stack.

It is probably fair to say that it is impossible to get a one size fits all general estimate for _STACK_MARGIN_, other that it should probably be more that 17 bytes.  I have used 32 bytes in this modification of the RTL.  This constant could be changed to a variable which is user assignable, but this will increase the code size of _fpc_stackcheck_.  Perhaps a compiler option similar to -Cs so that the user can specify a per project safety margin?

## _StackBottom_ initialization
_StackBottom_ is only initialized if the RTL is compiled with stack checking support. This means either the RTL is compiled with -SfSTACKCHECK to make stack checking work and this also add stack checking to RTL functions, or stack checking doesn't work properly at all.

An alternative could be to remove the _{$ifdef FPC_HAS_FEATURE}_ checks around the code that define the values of _StackLength_ and _StackBottom_.  This would imply that the needed information is available for stack checking in user code and the RTL can function withoutstack checking.