The low SRAM attiny controllers such as attin24 and attiny25 are supported by FPC but may require special handling in code generation since they only have an 8 bit stack pointer.  Most of the stack related code (e.g. stack initialization in /rtl/embedded/avr/start.inc, see code below) assumes that both the SPL and SPH registers exist:
```        // load stack pointer
        ldi r30,lo8(_stack_top)
        out 0x3d,r30
        ldi r30,hi8(_stack_top)
        out 0x3e,r30  
``` 
One could use a conditional define based on the value of the compiler defined macro _FPC_SRAMSIZE_ to exclude operations on SPH if not present.  This will work if the MCU is specified at compile time.  This will not work in the RTL since that is compiled based only on subarchitecture, the MCU is only known when the user program is compiled.

What happens with the above code when executed on low SRAM hardware?