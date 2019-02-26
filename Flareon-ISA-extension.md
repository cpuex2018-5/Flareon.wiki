# flareon ISA extension

## RV32-I
* lui (load upper immediate)
* auipc (add upper immediate to pc)
* jalr (jump and link register)
* lw (load word), sw (store word)
* beq, bne, blt, bge
* addi, xori, slli, srai, add, sub, xor

## I/O
### 動作
| mnemo   | 命令形式 | 補足など |
|:-------|:--------|:--------|
| w | `w  rs` | `rs`の内容の下位8bitをuartに送信する |
| r | `r  rd` | uartから受信した8bitを`rd`に入れる |

### 命令フォーマット

```
|31        20|19 15|14  12|11  7|6     0|
|000000000000|00000|funct3| reg | opcode|
|000000000000|  rs | 000  |00000|1111111| w (write)
|000000000000|00000| 001  |  rd |1111111| r (read)
```

## Floating Point
### 動作

#### RV32F standard extensionから
| mnemo   | 命令形式 | 補足など |
|:-------|:--------|:--------|
| flw     | `flw       frd, offset(rs)` | |
| fsw     | `fsw       frs, offset(rd)` | |
| fadd.s  | `fadd.s    frd, frs1, frs2` | |
| fsub.s  | `fsub.s    frd, frs1, frs2` | |
| fmul.s  | `fmul.s    frd, frs1, frs2` | |
| fdiv.s  | `fdiv.s    frd, frs1, frs2` | |
| fsqrt.s | `fsqrt.s   frd, frs`       | |
| feq.s   | `feq.s     rd, frs1, frs2` | frs1, frs2は浮動小数レジスタでrdは整数レジスタ <br> trueの場合は-1,falseの場合は0を入れる |
| fle.s   | `fle.s     rd, frs1, frs2` | 同上 |
| flt.s   | `flt.s     rd, frs1, frs2` | 同上 |

#### eevee original extension

| mnemo   | 命令形式 | 補足など |
|:-------|:--------|:--------|
| fmv.s  | `fmv.s      frd, frs` | |
| fneg.s | `fneg.s     frd, frs` | 符号反転 |
| fabs.s | `fabs.s     frd, frs` | レイトレで必要 |
| finv.s | `finv.s     frd, frs` | 逆数 |

### 命令フォーマット
#### RV32F standard extension
マニュアルに準ずる

#### eevee original extension

fmv.s, fneg.s, fabs.s, finv.s ([Flareon ISA](https://github.com/cpuex2018-5/Flareon/wiki/Flareon-ISA)を参照)

## pseudo-instruction

### RISC-V referenceから
| Pseudo Instruction | Base Instruction | Meaning |
|:-------------------|:-----------------|:--------|
| `la rd, symbol` | `auipc rd, symbol[31:12]` <br> `addi rd, rd, symbol[11:0]` | Load address |
| `lda rd, symbol` | `lui rd, symbol[31:12]` <br> `addi rd, rd, symbol[11:0]` | Load data address |
| `li rd, imm` | `addi rd, x0, imm` or <br> `lui rd, imm[31:12]` <br> `addi rd, rd, imm[11:0]` | Load immediate |
| `mv rd, rs` | `addi rd, rs, 0` | Copy registers |
| `neg rd, rs` | `sub rd, x0, rs` | Two's complement |
| `bgt rs, rt, offset` | `blt rt, rs, offset` | Branch if greater than |
| `ble rs, rt, offset` | `bge rt, rs, offset` | Branch if less than |
| ~`j offset`~ | ~`jal x0, offset`~ | ~Jump~ **Deprecated jal** |
| `jr rs` | `jalr x0, rs, 0` | Jump register |
| `ret` | `jalr x0, x1, 0` | Return from subroutine |
| `call offset` | `auipc x6, offset[31:12]` <br> `jalr x1, x6, offset[11:0]` | Call far-away subroutine |
| `tail offset` | `auipc x6, offset[31:12]` <br> `jalr x0, x6, offset[11:0]` | Tail-call far-away subroutine |

### flareon original
| Pseudo Instruction | Base Instruction | Meaning |
|:-------------------|:-----------------|:--------|
| `b offset` | `bge zero, zero, offset` | Branch unconditionally |
| `fli frd, label` | `lui frd, label[31:12]` <br> `addi frd, frd, label[11:0]` | Load immediate for float |
| `lwl rd, label(rs)` | (`label` はアセンブル時に計算) | rd <- label + rs |
| `swl rd, label(rs)` | (`label` はアセンブル時に計算) | label + rs <- rd |
| `flwl frd, label(frs)` | (`label` はアセンブル時に計算) | frd <- label + frs |
| `fswl frd, label(frs)` | (`label` はアセンブル時に計算) | label + frs <- frd |
| `lwd rd, label(imm)` | (`label` はアセンブル時に計算) | rd <- (label + imm) |
| `swd rd, label(imm)` | (`label` はアセンブル時に計算) | (label + imm) <- rd |
| `flwd frd, label(imm)` | (`label` はアセンブル時に計算) | frd <- (label + imm) |
| `fswd frd, label(imm)` | (`label` はアセンブル時に計算) | (label + imm) <- frd |