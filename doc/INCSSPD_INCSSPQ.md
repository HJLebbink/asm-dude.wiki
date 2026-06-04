<b>INCSSPD / INCSSPQ</b> — Increment Shadow Stack Pointer
<table>
	<tr>
		<td><b>Opcode/ Instruction</b></td>
		<td><b>Op / En</b></td>
		<td><b>64/32 bit Mode Support</b></td>
		<td><b>CPUID Feature Flag</b></td>
		<td><b>Description</b></td>
	</tr>
	<tr>
		<td>F3 0F AE /5 INCSSPD r32</td>
		<td>R</td>
		<td>V/V</td>
		<td>CET_SS</td>
		<td>Increment SSP by 4 * r32[7:0].</td>
	</tr>
	<tr>
		<td>F3 REX.W 0F AE /5 INCSSPQ r64</td>
		<td>R</td>
		<td>V/N.E.</td>
		<td>CET_SS</td>
		<td>Increment SSP by 8 * r64[7:0].</td>
	</tr>
</table>


### Instruction Operand Encoding
<table>
	<tr>
		<td><b>Op/En</b></td>
		<td><b>Tuple Type</b></td>
		<td><b>Operand 1</b></td>
		<td><b>Operand 2</b></td>
		<td><b>Operand 3</b></td>
		<td><b>Operand 4</b></td>
	</tr>
	<tr>
		<td>R</td>
		<td>N/A</td>
		<td>ModRM:r/m (r)</td>
		<td>N/A</td>
		<td>N/A</td>
		<td>N/A</td>
	</tr>
</table>


### Description

This instruction can be used to increment the current shadow stack pointer by the operand size of the instruction
times the unsigned 8-bit value specified by bits 7:0 in the source operand. The instruction performs a pop and
discard of the first and last element on the shadow stack in the range specified by the unsigned 8-bit value in bits
7:0 of the source operand.

### Operation

```java
IF CPL = 3
    IF (CR4.CET & IA32_U_CET.SH_STK_EN) = 0
        THEN #UD; FI;
ELSE
    IF (CR4.CET & IA32_S_CET.SH_STK_EN) = 0
        THEN #UD; FI;
FI;
IF (operand size is 64-bit)
    THEN
        Range ← R64[7:0];
        shadow_stack_load 8 bytes from SSP;
        IF Range > 0
            THEN shadow_stack_load 8 bytes from SSP + 8 * (Range - 1);
        FI;
        SSP ← SSP + Range * 8;
    ELSE
        Range ← R32[7:0];
        shadow_stack_load 4 bytes from SSP;
        IF Range > 0
            THEN shadow_stack_load 4 bytes from SSP + 4 * (Range - 1);
        FI;
        SSP ← SSP + Range * 4;
FI;
```
### Flags Affected

None.

### Intel C/C++ Compiler Intrinsic Equivalent
```c
INCSSPD void _incsspd(int);
INCSSPQ void _incsspq(int);
```

### Protected Mode Exceptions

<p>#UD
If the LOCK prefix is used.
If CR4.CET = 0.
IF CPL = 3 and IA32_U_CET.SH_STK_EN = 0.
IF CPL < 3 and IA32_S_CET.SH_STK_EN = 0.
<p>#PF(fault-code)
If a page fault occurs.

### Real-Address Mode Exceptions

<p>#UD
The INCSSP instruction is not recognized in real-address mode.

### Virtual-8086 Mode Exceptions

<p>#UD
The INCSSP instruction is not recognized in virtual-8086 mode.

### Compatibility Mode Exceptions

Same exceptions as in protected mode.

### 64-Bit Mode Exceptions

Same exceptions as in protected mode.

 --- 
<p align="right"><i>Source: Intel® 64 and IA-32 Architectures Software Developer's Manual, Combined Volumes (Order Number 325462-091US, March 2026)<br>Generated: 7-6-2026</i></p>
