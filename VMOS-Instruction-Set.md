# VMOS Instruction Set #
**As per the CS3502 Operating System Requirements, the VMOS Instruction Set contains the following 26 instructions. It is recommended you read the VMOS Instruction Format to accompany this document for better understanding, but a table is provided for you at the end of this document for easier reading.**

## Input/Output Instructions
### Read (RD)

### Write (WR)
## Arithmetic Instructions
### Move (MOV)
The `MOV` instruction will move the content of the first source register into the second source register.
* `MOV R1 R2` - _Move the content of register 1 into register 2. Register 1 and register 2 will both hold the same content._
### Add (ADD)
The `ADD` instruction will add the contents of the two source registers together and write the result of the addition into the specified destination register.
* `ADD R1 R2 R3` - _Add register 1 and register 2. Write the result into register 3._
### Subtract (SUB)
The `SUB` instruction will subtract the content of the first source register by the content of the second source register and write the result of the subtraction into the specified destination register.
* `SUB R1 R2 R3` - _Subtract register 1 by register 2. Write the results into register 3._
### Multiply (MUL)
The `MUL` instruction will 
### Divide (DIV)
### Set if Less Than (SLT)
## Conditional/Immediate Instructions
## Unconditional/Interrupt Instructions
