# Flareon-ISA

## structure
```
|31    25|24   20|19   15|14     12|11   7|6    0|
|e_funct7| e_rs2 | e_rs1 | e_funct | e_rd |opcode|

e_imm_sham = [24:20]
e_imm_i    = [31:20]
e_imm_s    = [31:25] + [11:7]
e_imm_u    = [31:12] << 12
e_imm_b    = ([31] + [7] + [30:25] + [11:8]) << 1
e_imm_j    = ([31] + [19:12] + [20] + [30:21]) << 1
```

## opcode
```
OP_IMM   = 0010011
OP_OP    = 0110011
BRANCH   = 1100011
OP_JALR  = 1100111
OP_AUIPC = 0010111
OP_LUI   = 0110111
OP_LOAD  = 0000011
LOAD_FP  = 0000111
OP_STORE = 0100011
STORE_FP = 0100111
OP_FP    = 1010011
OP_INOUT = 1111111
```

+ OP_IMM
```
| name | e_funct |               meaning                 |
| addi |   000   | reg[e_rd] = reg[e_rs1] + e_imm_i      |
| slli |   001   | reg[e_rd] = reg[e_rs1] << e_imm_sham  |
| xori |   100   | reg[e_rd] = reg[e_rs1] ^ e_imm_i      |
| srai |   101   | reg[e_rd] = reg[e_rs1] >>> e_imm_sham |
| andi |   111   | reg[e_rd] = reg[e_rs1] & e_imm_i      |
```
+ OP_LUI
```
| name |       meaning       |
| lui  | reg[e_rd] = e_imm_u |
```
+ OP_AUIPC
```
| name  |         meaning          |
| auipc | reg[e_rd] = pc + e_imm_u |
```
+ OP_JALR
```
| name |                 meaning                       |
| jalr | reg[e_rd] = pc + 4; pc = reg[e_rs1] + e_imm_i | 
```
+ OP_BRANCH
| name | e_funct |                     meaning                        |
| beq  |   000   | pc = pc + (reg[e_rs1] == reg[e_rs2] ? e_imm_b : 4) |
| bne  |   001   | pc = pc + (reg[e_rs1] != reg[e_rs2] ? e_imm_b : 4) |
| blt  |   100   | pc = pc + (reg[e_rs1] < reg[e_rs2] ? e_imm_b : 4)  |
| bge  |   101   | pc = pc + (reg[e_rs1] >= reg[e_rs2] ? e_imm_b : 4) |
```