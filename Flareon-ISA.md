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
| jalr | reg[e_rd] = pc + 1; pc = reg[e_rs1] + e_imm_i | 
```
+ OP_BRANCH
```
| name | e_funct |                     meaning                        |
| beq  |   000   | pc = pc + (reg[e_rs1] == reg[e_rs2] ? e_imm_b : 4) |
| bne  |   001   | pc = pc + (reg[e_rs1] != reg[e_rs2] ? e_imm_b : 4) |
| blt  |   100   | pc = pc + (reg[e_rs1] < reg[e_rs2] ? e_imm_b : 4)  |
| bge  |   101   | pc = pc + (reg[e_rs1] >= reg[e_rs2] ? e_imm_b : 4) |
```
+ OP_LOAD
```
| name |                 meaning               |
|  lw  | reg[e_rd] = mem[reg[e_rs1] + e_imm_i] |
```
+ OP_STORE
```
| name |                 meaning                |
|  sw  | mem[reg[e_rs1] + e_imm_s] = reg[e_rs2] |
```
+ OP_OP
```
| name | e_funct | e_funct7 | meaning |
| add  |   000   | 0000000  | reg[e_rd] = reg[e_rs1] + reg[e_rs2] |
| sub  |   000   | 0100000  | reg[e_rd] = reg[e_rs1] - reg[e_rs2] |
| xor  |   100   |    -     | reg[e_rd] = reg[e_rs1] ^ reg[e_rs2] |
```
+ LOAD_FP
```
| name |                 meaning                |
| flw  | freg[e_rd] = mem[reg[e_rs1] + e_imm_i] |
```
+ OP_STORE
```
| name |                 meaning                 |
| fsw  | mem[reg[e_rs1] + e_imm_s] = freg[e_rs2] |
```
+ OP_FP
```
| name  | e_funct7 | e_funct | meaning |
| fadd  | 0000000  |    -    | freg[e_rd] = freg[e_rs1] + freg[e_rs2]  |
| fsub  | 0000100  |    -    | freg[e_rd] = freg[e_rs1] - freg[e_rs2]  |
| fmul  | 0001000  |    -    | freg[e_rd] = freg[e_rs1] * freg[e_rs2]  |
| fdiv  | 0001100  |    -    | freg[e_rd] = freg[e_rs1] / freg[e_rs2]  |
| fsqrt | 0101100  |    -    | freg[e_rd] = sqrt(freg[e_rs1)           |
| feq   | 1010000  |   010   | freg[e_rd] = freg[e_rs1] == freg[e_rs2] |
| flt   | 1010000  |   001   | freg[e_rd] = freg[e_rs1] < freg[e_rs2]  |
| fle   | 1010000  |   000   | freg[e_rd] = freg[e_rs1] <= freg[e_rs2] |
| fmv   | 0010000  |   000   | freg[e_rd] = freg[e_rs1]                |
| fneg  | 0010000  |   001   | freg[e_rd] = -1 * freg[e_rs1]           |
| fabs  | 0010000  |   010   | freg[e_rd] = abs(freg[e_rs1])           |
| finv  | 0010000  |   011   | freg[e_rd] = inverse(freg[e_rs1])       |
```
+ OP_INOUT
```
| name  | e_funct |         meaning        |
| write |   000   | write(reg[e_rs1][7:0]) |  
| read  |   001   | read(reg[e_rd1][7:0])  |
```