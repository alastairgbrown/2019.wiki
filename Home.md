# Stack Based Processor

## Internal Registers and flags

There is a Program Counter (**PC**) that points to instruction words in memory.  Within the instruction word there a number of opcodes.  The current opcode being executed within the instruction word is pointed to by the slot pointer.  The opcodes are either 5 or 6 bits wide to suit different FPGA architectures - but either can compile into any architecture, there may be a logic inefficiency in doing so.  Having the opcode and instruction word architecture means that PC is always smaller than the data width for the processor as it will be concatenated with the slot pointer to support code execution jumps.

There is a Stack Pointer (**SP**) this points to whole words in memory - it can point to any word in memory and is the width of PC.  Opcodes that use SP will increment (push) or decrement (pop) SP as necessary to store and retrieve data from the stack.

There is a Top Register (**RT**) this contains the top most item of the stack, and is used to reference memory for load word (**LDW**) and store word (**STW**) operations and all ALU operations

There is a Next Register (**RN**) this contains the next item under top of stack and is used for store word (**STW**) and dual word ALU functions i.e. (**ADD**)


