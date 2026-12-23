# LoongArch 20 条指令的助记符

这套课设从 5 条指令扩展到 20 条。五级非流水 CPU 沿用相同的 20 条指令，改变每条指令在各时钟周期内的执行过程。

表中英文按含义拆解，便于记忆。具体操作数与执行效果见[操作数与数据通路](01-operands.md)。

## 算术和比较

| 助记符 | 英文拆解 | 记法 |
|---|---|---|
| `add.w` | Add · Word | 两个寄存器的值相加，取低 32 位 |
| `addi.w` | Add · Immediate · Word | I 指立即数，第二个加数来自指令的 si12 字段 |
| `sub.w` | Subtract · Word | 从 rj 的值中减去 rk 的值 |
| `slt` | Set if Less Than | 有符号比较，小于则把目的寄存器置 1，否则置 0 |
| `sltu` | Set if Less Than · Unsigned | U 指无符号比较，结果仍为 0 或 1 |

例如把 `0xFFFFFFFF` 与 1 比较。slt 将前者解释为 −1，结果为 1。sltu 将它解释为 4294967295，结果为 0。

## 按位逻辑

| 助记符 | 英文拆解 | 记法 |
|---|---|---|
| `and` | AND | 两位都为 1，结果位才为 1 |
| `or` | OR | 至少一位为 1，结果位就为 1 |
| `nor` | NOT OR | 先或后取反，两位都为 0 时结果位为 1 |
| `xor` | eXclusive OR | 异或，两位不同时结果位为 1 |

## 移位

| 助记符 | 英文拆解 | 记法 |
|---|---|---|
| `slli.w` | Shift · Left · Logical · Immediate · Word | 逻辑左移，低位补 0 |
| `srli.w` | Shift · Right · Logical · Immediate · Word | 逻辑右移，高位补 0 |
| `srai.w` | Shift · Right · Arithmetic · Immediate · Word | 算术右移，高位复制符号位 |

第二个字母表示方向，L 向左、R 向右。第三个字母表示补位规则，L 为逻辑移位、A 为算术移位。I 表示移位量由指令中的 5 位立即数给出。

## 立即数与访存

| 助记符 | 英文拆解 | 记法 |
|---|---|---|
| `lu12i.w` | Load · Upper · 12 · Immediate · Word | 从第 12 位起装入 20 位立即数，低 12 位清零 |
| `ld.w` | LoaD · Word | 从内存读一个 32 位字到 rd |
| `st.w` | STore · Word | 把 rd 中的 32 位字写到内存 |

`lu12i.w $r5, 0x12345` 使 r5 得到 `0x12345000`。接着执行 `addi.w $r5, $r5, 0x678`，r5 得到 `0x12345678`。用 addi.w 拼常数时要考虑低 12 位会被符号扩展。

## 分支和跳转

| 助记符 | 英文拆解 | 记法 |
|---|---|---|
| `beq` | Branch if EQual | 相等时跳转 |
| `bne` | Branch if Not Equal | 不相等时跳转 |
| `b` | Branch | 无条件 PC 相对跳转 |
| `bl` | Branch and Link | 无条件 PC 相对跳转，同时将 PC + 4 存入 r1 |
| `jirl` | J · I · R · L，Jump / Indirect / Register / Link | 以寄存器值为基址间接跳转，同时把 PC + 4 写入 rd |

Link 表示保存返回地址。调用函数时，bl 固定写 r1。函数返回时，`jirl $r0, $r1, 0` 读取 r1 作为目标地址，写入 r0 的值被丢弃。JIRL 一行是按字母整理的记忆提示。

## 容易混淆的字母

- `.w` 表示 Word，一个字为 32 位，即 4 字节。
- `sltu` 中的 U 是 Unsigned，`lu12i.w` 中的 U 是 Upper。
- `addi.w` 中的 I 表示 Immediate，`jirl` 中的 I 可用 Indirect 记忆。
- `bl` 中的 L 是 Link，`slli.w` 中两个 L 分别是 Left 和 Logical。

参考《龙芯架构 32 位精简版参考手册》§2.2.1～2.2.4（PDF 第 22～32 页）、课程设计指导手册 §4.3 和课程设计安排说明第 13～18 页。
