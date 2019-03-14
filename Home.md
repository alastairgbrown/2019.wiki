# Stack Based Processor

## Internal Registers and flags

There is a Program Counter (**PC**) that points to instruction words in memory.  Within the instruction word there a number of opcodes.  The current opcode being executed within the instruction word is pointed to by the slot pointer.  The opcodes are either 5 or 6 bits wide to suit different FPGA architectures - but either can compile into any architecture, there may be a logic inefficiency in doing so.  Having the opcode and instruction word architecture means that PC is always smaller than the data width for the processor as it will be concatenated with the slot pointer to support code execution jumps.

There is a Stack Pointer (**SP**) this points to whole words in memory - it can point to any word in memory and is the width of PC.  Opcodes that use SP will increment (push) or decrement (pop) SP as necessary to store and retrieve data from the stack.

There is a Top Register (**RT**) this contains the top most item of the stack, and is used to reference memory for load word (**LDW**) and store word (**STW**) operations and all ALU operations

There is a Next Register (**RN**) this contains the next item under top of stack and is used for STW and dual word ALU functions i.e. (**ADD**)

## Opcode Descriptions

**ISA 5 needs an extra opcode EXT to represent all its functions, this is not present in ISA6**

### **PFX** - prefix RT

Binary Code ISA5 : 0 nnnn - ISA 6 : 0n nnnn

Function : if the compile flag PFXPSH is set then a push of RT to the stack is first performed if **PF** is set. The least significant bits of the PFX opcode (4 bit for ISA5 5 bits for ISA6) are

### **LDW** - Load word from memory

Binary Code ISA 5 : 1 0000 - ISA 6 : 10 0000

Function : Replaces RT with the memory word pointed to by RT in memory

### **STW** - Store word in memory

Binary Code ISA 5 : 1 0001 - ISA 6 : 10 0001

Function : Writes RN to the memory word pointed to by RT

### **PSH** - Push RT onto stack

Binary Code ISA 5 : 1 0010 - ISA 6 : 10 0010

Function : Writes RN to the memory word pointed to by SP, and then increments SP. RT is written into RN.

### **POP** - Pop stack to RN

Binary Code ISA 5 : 1 0011 - ISA 6 : 10 0011

Function : RT is replaced by RN. RN is replaced by the memory word pointed to by SP, then decrements SP

### **SWP** - Swap the values of RT and RN

Binary Code ISA 5 : 1 0100 - ISA 6 : 10 0100

Function : RT and RN swap values

### **JNZ** - Jump execution to the word and slot pointed to by RT, if RT is not zero - Pop RT always

Binary Code ISA 5 : 1 0101 - ISA 6 : 10 0101

Function : if RT is not zero then PC and Slot are replaced by RT. RT is replaced by RN, RN is replaced by the memory word pointed to by SP, then decrements SP

### **JSR** - Jump execution to the word and slot pointed to by RT, RT is replaced by the return address.

Binary Code ISA 5 : 1 0110 - ISA 6 : 10 0110

Function : RT and PC', Slot' (next address) pair swap values

### **EXT** - Extend ISA5 Opcodes

Binary Code ISA 5 : 1 0111 - ISA 6 : 10 0111

Function : For ISA5 only, Prefix certain opcodes with EXT

