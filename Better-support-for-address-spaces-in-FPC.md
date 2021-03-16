# Introduction
FPC currently supports the _section_ modifier (which takes a section name as a string value) for variable and constant declarations. During assembler code generation the variable or constant is marked with the section name.  During linking the linker looks up the section name in the linker script and locates the variable starting at the section offset specified in the linker script (or passed as an option to the linker).  The compiler doesn't consider the specified section during code generation, leading to potential problems if the target requires different access instructions for different sections. Consider the case for AVR of placing information in EEPROM. Reading this value requires either instructions manipulating EEPROM registers (classic AVR) or a load instruction with an offset to the EEPROM in data space (newer avrxmega).

The Xtensa architecture maps different memory areas (flash, SRAM, external RAM) into a single virtual address space, so data access to different regions are handled in a similar way.  The ESP32 and ESP8266 controllers have certain memory regions with special use cases:
* IRAM - Instruction RAM used to store code that needs to execute from RAM. When flash memory is being written other flash access is blocked. Code that needs to run even when flash access is blocked needs to be located in this section.
* RTC fast memory - Code that gets executed after wake-up from deep sleep needs to reside here.
* RTC slow memory - Variables used by running in RTC memory needs to reside in this section.

Specifying memory sections for data is possible with the current section support in FPC.  Unfortunately the _section_ directive is not supported for procedures/functions. 

# Scope
Include mapped address support for variables/constants code generation, but only where byte level access is possible. Where access is involved (require more complicated semantics than byte level read or erase/write) it will not be supported. An example is programming of flash (.progmem) on AVR, which require paged erase/write semantics. This type of access should be provided by external functions.

Include _section_ directive for procedures/methods so that linker can place marked code according to linker map.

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
Note that `b` is declared with an initial value, so a section with the value `13` will be created in the generated executable. If the .eeprom section is written to the controller, this value will be loaded on access (if it isn't modified elsewhere).  Writing to variable `b` will result in the assigned value being written to EEPROM.  A variable (more specifically a read-only variable or constant) can be stored in the .progmem section, which will result in the data being stored in text/flash memory. Run time write acces to the .progmem section is not supported.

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
**This is work in progress, it currrently doesn't work properly across units!**

The general approach is to modify the current a_load_ref_reg, a_load_reg_ref and a_concat_copy code generation methods to force indirect access via the Z pointer if the standard LD/ST instructions cannot be used for access to the address space. The final access code is wrapped in new procedure checkLoadRefReg which selects the appropriate code path to access the address space.  If no section has been specified or the section is not recognized the standard _list.concat(taicpu.op_reg_ref(GetLoad(ref),reg,ref))_ call is made.

### Future improvements
* ~Currently the EEPROM read/write code is generated for each access. The code could be wrapped in a compiler proc to reduce code duplication.~ EEPROM access is now provided by controller units in RTL.  This also provides user access to call the EEPROM functionality directly.
* ~Associate supported sections with capabilities, such as readonly, read+write. At least the readonly capability should raise an error at declaration if a non-constant variable is located in a readonly section.~  Currently an internal error is generated in _a_load_reg_ref_ when a .progmem reference is encountered.

### Notes
* Preinitialized variables can also be placed in sections using this syntax: `b: byte = 4; section '.eeprom';
* Extract EEPROM section data from compiled ELF file: ```avr-objcopy -j .eeprom --set-section-flags=.eeprom="alloc,load" --change-section-lma .eeprom=0 -O ihex sectiontest.elf eepromdata.hex```
* Program EEPROM data using avrdude: ```avrdude -patmega328p -carduino -v -P/dev/ttyUSB0 -b57600 -e -Ueeprom:w:eepromdata.hex:i```
 
# Xtensa
Only require _section_ directive support for procedures/functions. Data is mapped into unified address space so no modifications are required to access data in various sections.

# Questions to ponder
1. Should a warning be issued if a section name is not recognized?  This could highlight typing errors such as specifying 'progmem' or 'flash' and not '.progmem' as section name. 

