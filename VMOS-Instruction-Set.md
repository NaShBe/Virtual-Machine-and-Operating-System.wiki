# VMOS Instruction Set #
**As per the CS3502 Operating System Requirements, the VMOS Instruction Set contains the following 27 instructions. It is recommended you read the VMOS Instruction Format to accompany this document for better understanding, but a table is provided for you at the end of this document for easier reading.**

## Input/Output Instructions
### Read (RD)
The `RD` instruction will call a `DMA-instruction` interrupt and request data be stored into the first source register from the specified address of the device grabbed at
### Write (WR)
## Arithmetic Instructions
### Move (MOV)
The `MOV` instruction will move the content of the first source register into the specified destination register (the second source register is ignored).
* `MOV R1 R2` - _Move the content of register 1 into register 2. Register 1 and register 2 will both hold the same content._
### Add (ADD)
The `ADD` instruction will add the contents of the two source registers together and write the result of the addition into the specified destination register.
* `ADD R1 R2 R3` - _Add register 1 and register 2. Write the result into register 3._
### Subtract (SUB)
The `SUB` instruction will subtract the content of the first source register by the content of the second source register and write the result of the subtraction into the specified destination register.
* `SUB R1 R2 R3` - _Subtract register 1 by register 2. Write the results into register 3._
### Multiply (MUL)
The `MUL` instruction will multiply the content of the first source register by the content of the second source register and write the product into the specified destination register.
* `MUL R1 R2 R3` - _Multiply register 1 and register 2. Write the product into register 3._
### Divide (DIV)
The `DIV` instruction will divide the content of the first source register by the content of the second source register and write the quotient into the specified destination register.
* `DIV R1 R2 R3` - _Divide register 1 by register 2. Write the quotient into register 3._
### Set if Less Than (SLT)
The `SLT` register will evaluate if the content of the first source register is less than the content of the second source register and write either `0` for if the evaluation concludes false or `1` for if the evaluation concludes true into the specified destination register.
* `SLT R1 R2 R3` - _Compare if the content of register 1 is less than the content in register 2. Write `0` for false or `1` for true into register 3._
## Conditional/Immediate Instructions
## Unconditional/Interrupt Instructions
