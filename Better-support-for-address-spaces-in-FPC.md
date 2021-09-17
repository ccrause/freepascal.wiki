# Introduction
FPC currently supports the _section_ modifier (which takes a section name as a string value) for variable and constant declarations. During assembler code generation the variable or constant is marked with the section name.  During linking the linker looks up the section name in the linker script and locates the variable starting at the section offset specified in the linker script (or passed as an option to the linker).  The compiler doesn't consider the specified section during code generation, leading to potential problems if the target requires different access instructions for different sections. Consider the case for AVR of placing information in EEPROM. Reading this value requires either instructions manipulating EEPROM registers (classic AVR) or a load instruction with an offset to the EEPROM in data space (newer avrxmega).

The Xtensa architecture maps different memory areas (flash, SRAM, external RAM) into a single virtual address space, so data access to different regions are handled in a similar way.  The ESP32 and ESP8266 controllers have certain memory regions with special use cases:
* IRAM - Instruction RAM used to store code that needs to execute from RAM. When flash memory is being written other flash access is blocked. Code that needs to run even when flash access is blocked needs to be located in this section.
* RTC fast memory - Code that gets executed after wake-up from deep sleep needs to reside here.
* RTC slow memory - Variables used by running in RTC memory needs to reside in this section.

Specifying memory sections for data is possible with the current section support in FPC.  Unfortunately the _section_ directive is not supported for procedures/functions. 

# Scope
Include mapped address support for variables/constants code generation, but only where byte level access is possible. Where access is involved (require more complicated semantics than byte level read or erase/write) it will not be supported. An example is programming of flash (.progmem) on AVR, which require paged erase/write semantics. This type of access should be provided by external functions.

Include _section_ directive for procedures/functions so that linker can place marked code according to linker map.

# Implementation
## AVR
### Usage
A variable can be stored in a user specified section as follows (existing functionality):
```pascal
var
  b: byte = 13; section '.eeprom';
```

Support has been added to the compiler to recognize and handle the section names `.eeprom` and `.progmem`.  This means that a user does not have to take care of loading/storing data in the correct section. For example the following code snippet illustrates how to load a value from EEPROM and use it in a calculation:
```pascal
var
  a: word;
  b: word = 13; section '.eeprom';

begin
  a := 10*b;
end.
```
Note that `b` is declared with an initial value, so a section with the value `13` will be created in the generated executable. If the .eeprom section is written to the controller, this value will be loaded on access (if it isn't modified elsewhere).  Writing to variable `b` will result in the assigned value being written to EEPROM.  A variable (more specifically a read-only variable or constant) can be stored in the .progmem section, which will result in the data being stored in text/flash memory. Write access to the .progmem section is not supported.  This is enforced at declaration time. Only constants, typed constants when assignments to typed constants have been disabled ({$J-} or {$WRTIEABLECONST OFF}) and string literals can therefore be placed in .progmem.  .progmem parameters can be passed by value, as a const or a constref.

New types referring to a section can be declared. Section declarations are only allowed for new type definitions, not type aliases.  This is to make overloaded procedure matching fit in with the existing code logic.
```pascal
type
  ByteInEEPROM = type Byte; section '.eeprom';

// This procedure treats val as a reference to EEPROM memory, generating the appropriate access to write to EEPROM
procedure init(var val: ByteInEEPROM); overload;
begin
  val := 42;
end;

// This procedure treats val as a reference to data space (no change from before)
procedure init(var val: Byte); overload;
begin
  val := 43;
end;

var
  x1: byte = 0; section '.eeprom';
  x2: byte;
begin
  init(x1);  // 42 will be written to EEPROM
  init(x2);  // 43 will be written to RAM or register, depending on optimization level
end.
```

### Section pointer example 
```pascal
type
  PByteInEEPROM = type PByte; section '.eeprom';

// This procedure treats val as a reference to EEPROM memory, generating the appropriate access to write to EEPROM
procedure init(pval: PByteInEEPROM); overload;
begin
  pval^ := 42;
end;

// This procedure treats val as a reference to data space (no change from before)
procedure init(pval: PByte); overload;
begin
  pval^ := 43;
end;

var
  x1: PByteInEEPROM = 0; 
  x2: byte;
begin
  init(@x1);  // 42 will be written to EEPROM
  init(@x2);  // 43 will be written to RAM or register, depending on optimization level
end.
```

This allows a user to call procedure _init_ with either a regular pointer pointing to data space or a pointer pointing to EEPROM space:
```pascal
var
  startA: byte;
  startB: byte; section '.eeprom';

begin
  // This will initialize RAM variable
  init(@startA);
  // This will initialize EEPROM variable, which will persist until EEPROM is overwritten or erased
  init(@startB);
end.
```

### Notes
* Preinitialized variables can also be placed in sections using this syntax: `b: byte = 4; section '.eeprom';`
* Typed constants can be placed in a section analogous to normal variables:
```
{WRITEABLECONST OFF}
const
  userMsg: array[0..4] of char = 'Hello'; section '.progmem';
```
* Untyped constants can also be placed in a section:
```
const
  userMsg: 'Hello'; section '.progmem';
```
* String literals in code can be placed in progmem (to reduce RAM usage) by specifying the local switch _literalStringsInProgmem_:
```
  {$literalStringsInProgmem+}
  writeln('Hello world'); // this  string will be directly stored and read from progmem
```
* Sectioned strings can be preferentially loaded into temp strings before searching for overloaded procedures using the local switch _convertSectionedStringsToTemp_. This favours the use of regular (unsectioned) string parameters.  Preferring a conversion from a sectioned string to a regular temporary string enables one to call procedures with regular string parameters using a sectioned string variable as input.  The disadvantage is that the code to convert a sectioned string to a regular temporary string adds to the executable size, while also consuming stack space.  The advantage is that one doesn't have to provide overloaded procedures with sectioned and regular parameters. Obviously the optimal choice will depend on the specific situation.
* An open array parameter type can also refer to a section by specifying an element type located in a section:
```
  type
    char_eeprom = type char; section '.eeprom';

  procedure Test(cont a: array of char_eeprom); // The values of parameter a will be accessed in eeprom
```
* Avoid (if possible) the storage of shortstring types in progmem or eeprom as a shortstring type will occupy 257 bytes regardless of the actual number of characters stored in the string. Rather use an array type to specify the exact number of elements to store.  In the example below _msgGreeting_ will only occupy 11 bytes.  The compiler will convert the array of char into a shortstring if required.
```
const
  msgGreeting: array[0..10] of char = 'Hello world'; section '.progmem';
```
### The trade-off
The use of sections to store data should reduce RAM usage, however there is a potential cost to pay for this: it requires extra access code and potential duplication of helper functionality leading to an increase in generated code size. The increase in generated code size can be minimized by:
* Using only one section per program if the use case allows for this (each section [progmem or eeprom] requires separate access code)
* Avoid calling the same RTL functions with both RAM based and section based data as this will lead to virtually duplicate functions getting linked in.  An example to **avoid** if possible:
```
const 
  str1: array[0..4] of char = 'Hello';
  str2: array[0..5] of char = ' world'; section '.progmem';

begin
  write(str1);
  write(str2);
end.
```
* Although the use of arrays of char leads to compact storage, in certain use cases the compiler may convert them into shortstrings before further use. In complex expressions temporary shortstrings will be created on the stack which negates some the advantage of not copying an array of char to RAM on startup.
* Read access to both progmem and eeprom sections will typically be a little bit slower than normal RAM based access.  Write access to eeprom is much slower, although this should not be much of a concern - eeprom has limited erase/write life so should be written to relatively infrequently. Write access to progmem is not supported.

### Section support for procedures
Support to associate section information with procedures and functions has been implemented. The startup code has been modified (so far only for the avrsim controller) to follow more or less the [avr-libc .initN sections](https://www.nongnu.org/avr-libc/user-manual/mem_sections.html#sec_dot_init):
* entry point - First instruction jumps to the linker provided label `__trampolines_end`. After the jump instruction follows the interrupt vector table. This code is diferent for each controller.
* Progmem data (if defined) is placed next.  The `__trampolines_end` label points to the first address after this location.
*  .init0 - not used, available for user code
*  .init1 - not used, available for user code
*  .init2 - Code to initialize zero register and stack pointer
*  .init3 - not used, available for user code
*  .init4 - Code to copy initialized variables to RAM and zero memory for uninitialized variables.
*  .init4 - .init8 - not used, available for user code
* .init9 - Jump to main

Note that the finalization code generated by FPC follows directly after the rest of the code, before the .finiN sections start.  Currently it isn't possible to replace FPC generated finalization code or insert code via a .fini section that would execute after the finalization code.

Example:
```
program test;

// Store MCU startup status early and set to 0 so that e.g. watchdog resets can be determined

var
  startupMCUSR: byte; section '.noinit';

// This should be marked noreturn since it should fall through into the next init section
procedure saveMCUSR; noreturn; section '.init1';
begin
  startupMCUSR := MCUSR;
  MCUSR := 0;
end;

begin
  if startupMCUSR = 1 then
    writeln('Reset cause: Power-on');
end. 
```
#### Potential uses of .init sections
* [Stack painting](https://www.avrfreaks.net/forum/soft-c-avrgcc-monitoring-stack-usage?page=all) before startup code initializes memory.
* [Enabling external RAM](https://www.avrfreaks.net/forum/using-init1-section-gcc).
* [Setting clock prescaler](https://arduino.stackexchange.com/a/47395) as early as possible

### Random information
* Extract EEPROM section data from compiled ELF file: ```avr-objcopy -j .eeprom --set-section-flags=.eeprom="alloc,load" --change-section-lma .eeprom=0 -O ihex sectiontest.elf eepromdata.hex```
* Program EEPROM data using avrdude: ```avrdude -patmega328p -carduino -v -P/dev/ttyUSB0 -b57600 -e -Ueeprom:w:eepromdata.hex:i```
 
# Xtensa
Only require _section_ directive support for procedures/functions. Data is mapped into unified address space so no modifications are required to access data in various sections.

# Questions to ponder
1. Should a warning be issued if a section name is not recognized?  This could highlight typing errors such as specifying 'progmem' or 'flash' and not '.progmem' as section name. 

