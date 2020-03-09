# VMOS Instruction Format

## Arithmetic Instructions
### Summary
### Formatting
| ***bytes*** | 2 | 6 | 4 | 4 | 4 | 12 |
|-------|---|--------|--------|--------|-------|---------|
| ***field*** | R | OPCODE | S-reg1 | S-reg2 | D-reg | padding |
* The `R` field should *always* be `00` for an arithmetic instruction
* The `OPCODE` field should contain the opcode for an arithmetic instruction (check the instruction set for these)
* The `S-reg1` field holds the first operand, generally the register holding a value to be acted upon arithmetically
* The `S-reg2` field holds the second operand, generally the register holding a value to manipulate `S-reg1`'s value
* The `D-reg` field holds the last operand, generally the register to hold the result of any operation
* The `padding` field should contain nothing but zeros, otherwise it will cause a `undefined instruction` interrupt
### Conditions
## Conditional/Immediate Instructions
### Summary
### Formatting
### Conditions
## Unconditional Jump/Interrupt Instructions
### Summary
### Formatting
### Conditions
## Input/Output Instructions
### Summary
### Formatting
### Conditions