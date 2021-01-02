# Introduction
FPC currently supports the _section_ modifier (which takes a section name as a string value) for variable and constant declarations. During assembler code generation the variable or constant is marked with the section name.  During linking the linker looks up the section name in the linker script and locates the variable starting at the section offset specified in the linker script (or passed as an option to the linker).  The compiler doesn't consider the specified section during code generation, leading to potential problems if the target requires different access instructions for different sections. Consider the case for AVR of placing information in EEPROM. Reading this value requires either instructions manipulating EEPROM registers (classic AVR) or a load instruction with an offset to the EEPROM in data space (newer avrxmega).

# Scope
Include mapped address support for variables/constants code generation, but only where byte level access is possible. Where access is involved (require more complicated semantics than byte level read or erase/write) it will not be supported. An example is programming of flash (.progmem) on AVR, which require paged erase/write semantics. This type of access should be provided by external functions.

# Implementation
## AVR
The general approach is to modify the current a_load_ref_reg, a_load_reg_ref and a_concat_copy code generation methods to force indirect access via the Z pointer if the standard LD/ST instructions cannot be used for access to the address space. The final access code is wrapped in new procedure checkLoadRefReg which selects the appropriate code path to access the address space.  If no section has been specified or the section is not recognized the standard _list.concat(taicpu.op_reg_ref(GetLoad(ref),reg,ref))_ call is made.


# Questions to ponder
1. Should a warning be issued if a section name is not recognized?  This could highlight typing errors such as specifying 'progmem' or 'flash' and not '.progmem' as section name.

The AVR architecture uses different address spaces with potentially different access methods [1].  Currently constant data (messages, bitmaps etc.) are stored in flash and copied to RAM by the start-up code.  Data access makes use of the LD* instructions (and ST* if the data is writeable).  Accessing e.g. read-only data directly from flash saves RAM space - this can be done byt informing the linker to locate the data in the progmem section.  While one can use the section modifier to inform the linker to place data in specific address spaces it still require user supplied access code.  This leads to code and maintenance duplication for the user to cater for different memory spaces, with associated code bloat.

The xtensa architecture has several address regions that can be used for different purposes [2]. One example would be to place time critical interrupt code in the IRAM address space.  The DRAM space can also be used to store constant data which can be accessed from an interrupt routine. Several other address spaces are available for specific use cases [3].

FPC can use the section modifier to specify which address space should be used for data.  It is however very limited in that the code generator is not aware of the potentially different address spaces that can be specified, hence it is up to the user to provide the correct access code (for AVR).  The section modifier also takes a user supplied string, which currently isn't checked for sensible or allowed values.  I want to propose a unified mechanism for specifying both data and instruction address spaces using the same syntax for functions/procedures and variables, together with implementing the necessary access functionality as required (mainly AVR) for the compiler to generate the appropriate code without further user involvement.

The first proposal is to extend the section modifier to accept predefined (target specific) keywords (flash, eeprom, iram, dram, rtc_noinit and others), e.g.:
// AVR const data in flash
const
  smileyGlyph: array[0..6] of byte = (19, 35, 64, 92, 64, 35, 19); section flash;  // keep data in flash, read using spm (or LD* for newer AVRs)

// AVR Read/write access to data stored in EEPROM
var
  restartCount: byte; section eeprom; // If one needs a fixed location, perhaps use in combination with absolute?

// Xtensa interrupt handler user code
procedure encoderPulse; section iram;

// Xtensa code that executes after wakeup from deep sleep
procedure afterDeepSleep; section rtc_iram;

// Xtensa variable that retains value after deep sleep:
var
  oldState: uint32; section rtc_slow_data;

The alternative is to skip the section modifier and simply use the various keywords (flash, iram etc.) as modifiers.  Not sure if there is any advantage of this compared to the first proposal.

Critique, improvements and other use cases to consider would be appreciated.

[1] https://gcc.gnu.org/onlinedocs/gcc/Named-Address-Spaces.html#AVR-Named-Address-Spaces
[2] https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-guides/general-notes.html#memory-layout
[3] https://github.com/espressif/esp-idf/blob/7b7c641076ef4c5dff7b994170d445bbb46f81ab/components/xtensa/include/esp_attr.h#L21

