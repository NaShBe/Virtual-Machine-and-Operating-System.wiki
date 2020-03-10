# VMOS Instruction Format
**It is recommended you read the [VMOS Instruction Set](https://github.com/NaShBe/Virtual-Machine-and-Operating-System/wiki/VMOS-Instruction-Set) to accompany this document for better understanding or have up a copy for reference. For convenient reading, a table is provided for you at the end of this document.**
## General Information
VMOS is a 32-bit architecture with fixed instruction lengths. Each instruction contains a two-bit format identifier, a six-bit opcode identifier, and a remaining 24 bits for variable data.
| ***bits:***  | 2      | 6      | 24   |
|-------------|--------|--------|------|
| ***field:*** | FORMAT | OPCODE | Data |

VMOS has four different instruction formats for specific subsets of instructions:
* **Arithmetic** (`R`), which provides formatting for mathematical instructions such as `MOV`, `ADD`, `SUB`, `MUL`, and `DIV`
* **Conditional Jump/Immediate** (`I`), which provides formatting for immediate value and branch instructions such as `MOVI` and `BNE`
   * ***NOTE: ST and LD instructions are treated as branch instructions (covered below)***
* **Unconditional Jump** (`J`), which provides formatting for the `JUMP` and `HLT` instructions
   * ***NOTE: This format is used for software interrupts as well (covered below)***
* **Input/Output** (`IO`), which provides formatting for the `RD` and `WR` instructions
## Arithmetic Instructions
### Summary
The arithmetic instructions of the [VMOS Instruction Set](https://github.com/NaShBe/Virtual-Machine-and-Operating-System/wiki/VMOS-Instruction-Set) are a set of instructions that perform binary mathematical operations. The two operands, `S-reg1` and `S-reg2` (source register 1 and 2 respectively), are the registers that hold the values to either add, subtract, multiply, divide, or compare together. The result of these values are stored into a destination register specified as `D-reg`.
### Formatting
| ***bits:*** | 2 | 6 | 4 | 4 | 4 | 12 |
|-------|---|--------|--------|--------|-------|---------|
| ***field:*** | R | OPCODE | S-reg1 | S-reg2 | D-reg | padding |
* The `R` field should *always* be `00` for an arithmetic instruction
* The `OPCODE` field should contain the opcode for an arithmetic instruction (check the [instruction set](https://github.com/NaShBe/Virtual-Machine-and-Operating-System/wiki/VMOS-Instruction-Set) for these)
* The `S-reg1` field holds the first operand, generally the register holding a value to be acted upon arithmetically
* The `S-reg2` field holds the second operand, generally the register holding a value to manipulate `S-reg1`'s value
* The `D-reg` field holds the last operand, generally the register to hold the result of any operation
* The `padding` field should contain nothing but zeros for all 12 bits
### Conditions
* The `padding` field must contain nothing but zeros, otherwise it will cause an `undefined instruction` interrupt
* The `R` field must always be `00`, otherwise it will cause an `undefined instruction` interrupt
* The `OPCODE` field must be a valid arithmetic opcode value, otherwise it will cause an `undefined instruction` interrupt
## Conditional/Immediate Instructions
### Summary
### Formatting
#### Conditional Branching Instructions
| ***bits:***  | 2      | 6      | 4     | 4     | 16                |
|--------------|--------|--------|-------|-------|-------------------|
| ***field:*** | I | OPCODE | B-reg | D-reg | address |
#### Immediate Value Instructions
| ***bits:***  | 2      | 6      | 4     | 4     | 16                |
|--------------|--------|--------|-------|-------|-------------------|
| ***field:*** | I | OPCODE | B-reg | padding | immediate value |
* The `I` field should *always* be `01` for conditional branch/immediate instructions
##### For Conditional Branch Instructions:
* The `B-reg` field holds the first operand, which is the register to have its content compared
* The `D-reg` field holds the second operand, which is the register that will have its content compared with `B-reg`'s content
* The `address` field is the address that will be jumped to if the comparison is true
##### For Immediate Value Instructions:
* The `B-reg` field is the only operand, which is the register that will have its content modified by the instruction
* The `padding` field (relabeled from `d-reg`) must contain nothing but zeros
* The `immediate` field is the value that will be used to modify the `b-reg` content depending on the instruction
##### For Store/Load Instructions:
* The `B-reg` field is the first operand, which is the register that holds the base address to store to or load from
* The `D-reg` field is the second operand, which is the register that will have its content stored in memory or loaded from memory
* The `address` field is the offset from the address held in `B-reg`:
   * Effective address stored/loaded: Content of `B-reg` + `address`
### Conditions
* For immediate value instructions, `D-reg` is never used and so should be replaced with zeroed `padding` instead, otherwise it will cause an `undefined instruction` interrupt
## Unconditional Jump/Interrupt Instructions
### Summary
### Formatting
### Conditions
## Input/Output Instructions
### Summary
### Formatting
### Conditions