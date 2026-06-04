<b>KSHIFTRW / KSHIFTRB / KSHIFTRQ / KSHIFTRD</b> — Shift Right Mask Registers
<table>
	<tr>
		<td><b>Opcode/ Instruction</b></td>
		<td><b>Op/En</b></td>
		<td><b>64/32 bit Mode Support</b></td>
		<td><b>CPUID Feature Flag</b></td>
		<td><b>Description</b></td>
	</tr>
	<tr>
		<td>VEX.L0.66.0F3A.W1 30 /r KSHIFTRW k1, k2, imm8</td>
		<td>RRI</td>
		<td>V/V</td>
		<td>AVX512F OR AVX10.1</td>
		<td>Shift right 16 bits in k2 by immediate and write result in k1.</td>
	</tr>
	<tr>
		<td>VEX.L0.66.0F3A.W0 30 /r KSHIFTRB k1, k2, imm8</td>
		<td>RRI</td>
		<td>V/V</td>
		<td>AVX512DQ OR AVX10.1</td>
		<td>Shift right 8 bits in k2 by immediate and write result in k1.</td>
	</tr>
	<tr>
		<td>VEX.L0.66.0F3A.W1 31 /r KSHIFTRQ k1, k2, imm8</td>
		<td>RRI</td>
		<td>V/V</td>
		<td>AVX512BW OR AVX10.1</td>
		<td>Shift right 64 bits in k2 by immediate and write result in k1.</td>
	</tr>
	<tr>
		<td>VEX.L0.66.0F3A.W0 31 /r KSHIFTRD k1, k2, imm8</td>
		<td>RRI</td>
		<td>V/V</td>
		<td>AVX512BW OR AVX10.1</td>
		<td>Shift right 32 bits in k2 by immediate and write result in k1.</td>
	</tr>
</table>


### Instruction Operand Encoding
<table>
	<tr>
		<td><b>Op/En</b></td>
		<td><b>Operand 1</b></td>
		<td><b>Operand 2</b></td>
		<td><b>Operand 3</b></td>
	</tr>
	<tr>
		<td>RRI</td>
		<td>ModRM:reg (w)</td>
		<td>ModRM:r/m (r, ModRM:[7:6] must be 11b)</td>
		<td>imm8</td>
	</tr>
</table>


### Description

Shifts 8/16/32/64 bits in the second operand (source operand) right by the count specified in immediate and place
the least significant 8/16/32/64 bits of the result in the destination operand. The higher bits of the destination are
zero-extended. The destination is set to zero if the count value is greater than 7 (for byte shift), 15 (for word shift),
31 (for doubleword shift) or 63 (for quadword shift).

### Operation


#### KSHIFTRW

```java
COUNT ← imm8[7:0]
DEST[MAX_KL-1:0] ← 0
IF COUNT <=15
    THEN DEST[15:0] ← SRC1[15:0] >> COUNT;
FI;
```
#### KSHIFTRB

```java
COUNT ← imm8[7:0]
DEST[MAX_KL-1:0] ← 0
IF COUNT <=7
        THEN DEST[7:0] ← SRC1[7:0] >> COUNT;
FI;
```
#### KSHIFTRQ

```java
COUNT ← imm8[7:0]
DEST[MAX_KL-1:0] ← 0
IF COUNT <=63
        THEN DEST[63:0] ← SRC1[63:0] >> COUNT;
FI;
```

#### KSHIFTRD

```java
COUNT ← imm8[7:0]
DEST[MAX_KL-1:0] ← 0
IF COUNT <=31
        THEN DEST[31:0] ← SRC1[31:0] >> COUNT;
FI;
```
### Intel C/C++ Compiler Intrinsic Equivalent
```c
Compiler auto generates KSHIFTRW when needed.
```
### Flags Affected

None.

### SIMD Floating-Point Exceptions

None.

### Other Exceptions

See Table 2-65, “TYPE K20 Exception Definition (VEX-Encoded OpMask Instructions w/o Memory Arg).”

 --- 
<p align="right"><i>Source: Intel® 64 and IA-32 Architectures Software Developer's Manual, Combined Volumes (Order Number 325462-091US, March 2026)<br>Generated: 7-6-2026</i></p>
