The 6502 processor provides several ways in which the data used by an instruction is accessed.   

Some instructions support several different modes while others may only support one.  
Following is a description of the 13 different addressing modes existing in this CPU.  

**Sources**:
- [Official 6502 datasheet](http://archive.6502.org/datasheets/rockwell_r650x_r651x.pdf)
- [Nesdev wiki](http://wiki.nesdev.com/w/index.php/CPU_addressing_modes)
- [http://obelisk.me.uk/6502/addressing.html](http://obelisk.me.uk/6502/addressing.html)

**Notes** 
- I will use the mode names refered in the official datasheet. Some sites use different names for some modes (PreIndexed and PostIndexed for `Indexed Indirect` and `Indirect Indexed` respectivelly)
- Some sites don't directly describe some X/Y variations, here I explicitly specify them as I think documentation should be very explicit.

## Accumulator
This form of addressing is represented with a one byte instruction, IMPLYING an operation on the accumulator register.  
In other words, operations using this mode will have the accumulator as their source of data.

## Immediate
The second byte of the instruction contains the operand, with no further memory addressing required.  
Immediate addressing allows the programmer to directly specify an 8 bit constant within the instruction.
In assembler language it is indicated by a '#' symbol followed by an numeric expression.

## Absolute
Instructions using absolute addressing contain a full 16 bit address to identify the target location.
The second byte of the instruction specified the eight lower bits of the effective address
while the third byte specifies the eight high order bits.

## ZeroPage
Capable of addressing only the first 256 bytes of the CPU's memory map.
Similar to `Absolute` mode for the first 256 bytes.  
One big difference is that only one byte is used to specify this address.

## Indexed ZeroPage X/Y
The effective address is calculated by adding the second byte to the contents of the index register (X or Y).
The content of the second byte references a location in page zero. Additionally, no carry is added
to the high order eight bits of memory and crossing of page boundaries does not occur.
 
## AbsoluteIndexed X/Y
The effective address is formed by adding the contents of X or Y  to the address contained in the second and
third bytes of the instruction.

## Implied
The address containing the operand is implicitly stated in the operation code of the instruction

## Relative
Used only with branch instructions and establishes a destination for the conditional branch.
The second byte of the instruction is an operand. This operand is an offset which is added to
he program counter when the counter is set the next instruction.
The range of the offset is 1 byte signed (-128 to +127)

## Indirect
The instruction contains a 16 bit address which identifies the location of the least significant byte of
another 16 bit memory address which is the real target of the instruction.  
The second byte of the instruction contains the low order byte of a memory location.  
The high order eight bits of that memory location are contained in the third byte of the instruction.  
The contents of the fully specified memory location are the low order byte of the effective address.  
The next memory location contains the igh order byte of the effective address which is loaded into the
sixteen bits of the program counter.

## IndexedIndirect
Used only with the X register.
-Indexed indirect addressing is normally used in conjunction with a table of address held on zero page.
-The address of the table is taken from the instruction and the X register added to it (with zero page wrap
 around)
-to give the location of the least significant byte of the target address.

The second byte of the instruction is added to the contents of index register X discarding the carry.
The result of this addition points to a memory location on page zero which contains the low order byte of
the effective address.
The next memory location in page zero contains the high order byte of the effective address.
Both memory locations specifying the effective address must be in page zero.

## IndexedIndirect
Used only with the Y register
Indirect indirect addressing is the most common indirection mode used on the 6502. In instruction contains
the zero page location of the least significant byte of 16 bit address. The Y register is dynamically added to
this value to generated the actual target address for operation.

The second byte of the instruction points to a memory location in page zero.  
The contents of this memory location are added to the contents of index register Y.  
The result is the low order byte of the effective address.  
The carry from this addition is added to the contents of the next page zero memory location to form
the high order byte of the effective address.