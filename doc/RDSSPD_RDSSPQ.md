<b>RDSSPD / RDSSPQ</b> — Read Shadow Stack Pointer
<table>
	<tr>
		<td><b>Opcode/ Instruction</b></td>
		<td><b>Op/ En</b></td>
		<td><b>64/32 bit Mode Support</b></td>
		<td><b>CPUID Feature Flag</b></td>
		<td><b>Description</b></td>
	</tr>
	<tr>
		<td>F3 0F 1E /1 (mod=11) RDSSPD r32</td>
		<td>R</td>
		<td>V/V</td>
		<td>CET_SS</td>
		<td>Copy low 32 bits of shadow stack pointer (SSP) to r32.</td>
	</tr>
	<tr>
		<td>F3 REX.W 0F 1E /1 (mod=11) RDSSPQ r64</td>
		<td>R</td>
		<td>V/N.E.</td>
		<td>CET_SS</td>
		<td>Copies shadow stack pointer (SSP) to r64.</td>
	</tr>
</table>


### Instruction Operand Encoding
<table>
	<tr>
		<td><b>Op/En</b></td>
		<td><b>Operand 1</b></td>
		<td><b>Operand 2</b></td>
		<td><b>Operand 3</b></td>
		<td><b>Operand 4</b></td>
	</tr>
	<tr>
		<td>R</td>
		<td>ModRM:r/m (w)</td>
		<td>N/A</td>
		<td>N/A</td>
		<td>N/A</td>
	</tr>
</table>


### Description

Copies the current shadow stack pointer (SSP) register to the register destination. This opcode is a NOP when CET
shadow stacks are not enabled and on processors that do not support CET.

### Operation

```java
IF CPL = 3
    IF CR4.CET & IA32_U_CET.SH_STK_EN
        IF (operand size is 64 bit)
            THEN
                Dest ← SSP;
            ELSE
                Dest ← SSP[31:0];
        FI;
    FI;
ELSE
    IF CR4.CET & IA32_S_CET.SH_STK_EN
        IF (operand size is 64 bit)
            THEN
                Dest ← SSP;
            ELSE
                Dest ← SSP[31:0];
        FI;
    FI;
FI;
```
### Flags Affected

None.

### C/C++ Compiler Intrinsic Equivalent
```c
RDSSPD__int32 _rdsspd_i32(void);
RDSSPQ__int64 _rdsspq_i64(void);
```
### Exceptions (All Operating Modes)

<p>#UD
If the LOCK prefix is used.

 --- 
<p align="right"><i>Source: Intel® 64 and IA-32 Architectures Software Developer's Manual, Combined Volumes (Order Number 325462-091US, March 2026)<br>Generated: 7-6-2026</i></p>
