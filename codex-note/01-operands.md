# LoongArch 20 条指令的操作数与数据通路

读 `sub.w $r5, $r3, $r4` 时，先把它写成 `GR[5] ← GR[3] − GR[4]`。按这个顺序看波形，就能分清寄存器编号、读出的值和送给 ALU 的输入。

- `rd = 5` 是写地址。写回数据是减法结果。
- `rj = 3`、`rk = 4` 是两个读地址。若寄存器里分别存着 10 和 2，则 ALU 收到的是 10 和 2，结果为 8。
- 下表用 `J`、`K`、`D` 表示指令执行前的 `GR[rj]`、`GR[rk]`、`GR[rd]`。用 `S` 表示符号扩展至 32 位的 `si12`，用 `P` 表示当前指令的 PC。横线表示该输入对结果无影响。

## 先看字段，再看读口

| 字段 | 指令位 | 用途 |
|---|---|---|
| `rd` | `inst[4:0]` | 通常选目的寄存器。存数、条件分支时选第二个源寄存器 |
| `rj` | `inst[9:5]` | 第一读地址，可提供运算数据、访存基址或跳转基址 |
| `rk` | `inst[14:10]` | 双寄存器运算的第二读地址 |
| `ui5` | `inst[14:10]` | 直接给出移位量，范围 0～31 |
| `si12` | `inst[21:10]` | 加法立即数或访存字节偏移 |
| `si20` | `inst[24:5]` | 构造结果的高 20 位 |
| `offs16` | `inst[25:10]` | 条件分支和 jirl 的偏移编码 |
| `offs26` | `{inst[9:0], inst[25:10]}` | b、bl 的偏移编码，注意高低段拼接顺序 |

同一段比特的含义由指令决定。若 `inst[14:10] = 5`，`add.w` 要读 5 号寄存器，`slli.w` 则直接左移 5 位。移位器只使用第二操作数的低 5 位，因此可复用 si12 的立即数通路。

## ALU 的预期输入

表中按这套单周期 CPU 的设计列出有效输入。配套练习源码包含待调试的逻辑，查错时可用此表作对照。

| 指令及汇编顺序 | alu_src1 | alu_src2 | 执行效果 |
|---|---|---|---|
| `add.w rd, rj, rk` | J | K | rd 写入 J + K |
| `addi.w rd, rj, si12` | J | S | rd 写入 J + S |
| `sub.w rd, rj, rk` | J | K | rd 写入 J − K |
| `slt rd, rj, rk` | J | K | 有符号比较 J < K，成立写 1，否则写 0 |
| `sltu rd, rj, rk` | J | K | 无符号比较 J < K，成立写 1，否则写 0 |
| `and rd, rj, rk` | J | K | rd 写入 J 与 K 的按位与 |
| `or rd, rj, rk` | J | K | rd 写入 J 与 K 的按位或 |
| `nor rd, rj, rk` | J | K | 先按位或，再逐位取反写入 rd |
| `xor rd, rj, rk` | J | K | rd 写入 J 与 K 的按位异或 |
| `slli.w rd, rj, ui5` | J | 低 5 位为 ui5 | J 左移 ui5 位，低位补零 |
| `srli.w rd, rj, ui5` | J | 低 5 位为 ui5 | J 右移 ui5 位，高位补零 |
| `srai.w rd, rj, ui5` | J | 低 5 位为 ui5 | J 右移 ui5 位，高位补 J 的符号位 |
| `lu12i.w rd, si20` | — | `{si20, 12'b0}` | 直接将第二操作数写入 rd |
| `ld.w rd, rj, si12` | J | S | 地址为 J + S，读出的字写入 rd |
| `st.w rd, rj, si12` | J | S | 地址为 J + S，把 D 写入该地址 |
| `beq rj, rd, offs16` | — | — | J = D 时跳到 P + Δ16 |
| `bne rj, rd, offs16` | — | — | J ≠ D 时跳到 P + Δ16 |
| `b offs26` | — | — | 跳到 P + Δ26 |
| `bl offs26` | P | 4 | r1 写入 P + 4，跳到 P + Δ26 |
| `jirl rd, rj, offs16` | P | 4 | rd 写入 P + 4，跳到 J + Δ16 |

三条移位指令均将结果写入 rd。条件分支未跳转时顺序执行 P + 4。寄存器结果保留 32 位，写入 r0 的值会被丢弃。

## 三处容易接错的线

### 第二读口和 ALU 第二输入

```verilog
assign src_reg_is_rd = inst_beq | inst_bne | inst_st_w;
assign rf_raddr2 = src_reg_is_rd ? rd : rk;
assign alu_src2 = src2_is_imm ? imm : rkd_value;
assign data_sram_wdata = rkd_value;
```

`rkd_value` 是第二读口的输出。以 `st.w $r5, $r3, 8` 为例，若 r3 存 100、r5 存 666，ALU 用 100 和 8 算出地址 108。第二读口读出的 666 直接送给写数据端口。

### 移位数和被移位的数据

```verilog
assign sll_result = alu_src1 << alu_src2[4:0];
assign srl_result = alu_src1 >> alu_src2[4:0];
assign sra_result = $signed(alu_src1) >>> alu_src2[4:0];
```

用 10 和 2 检查次序。10 左移 2 位得到 40，交换输入则得到 2048。检查右移时可用 `0x80000000` 右移 1 位，逻辑右移得到 `0x40000000`，算术右移得到 `0xC0000000`。

### 跳转目标和返回地址

Δ16、Δ26 表示从机器码还原的有符号字节偏移。汇编中直接填写的数值偏移已按字节计，解码时才从机器码字段还原。

```verilog
wire [31:0] delta16 = {{14{i16[15]}}, i16, 2'b00};
wire [31:0] delta26 = {{ 4{i26[25]}}, i26, 2'b00};
```

`i16 = 16'hFFFF` 表示 −1 个指令长度，Δ16 为 −4 字节。若 P 为 `0x1000`，条件成立的 bne 跳到 `0x0FFC`。jirl 用 J 作基址，同一偏移得到 J − 4。

bl 和 jirl 由分支单元算目标，ALU 同时算 P + 4。写地址由 `dst_is_r1 ? 5'd1 : rd` 选择。bl 固定写 r1，jirl 由 rd 指定。常用的 `jirl $r0, $r1, 0` 跳回 r1 保存的地址，丢弃本次产生的返回地址。

## 查阅位置

- [mycpu_top.v](../02_cpu20_single/mycpu_env/myCPU/mycpu_top.v) 中从 `rf_raddr2` 跟到 `rkd_value`、`alu_src2` 和 `data_sram_wdata`，再核对 `u_alu` 的实际接线。
- [alu.v](../02_cpu20_single/mycpu_env/myCPU/alu.v) 中对照加减法、比较、移位及最终结果选择。
- 《龙芯架构 32 位精简版参考手册》§2.2，PDF 第 22～32 页。课程设计指导手册 §4.3，尤其是 PDF 第 100～103 页的控制信号、图 4.11 和图 4.12。
- [20 条指令助记符](02-instruction-mnemonics.md)
