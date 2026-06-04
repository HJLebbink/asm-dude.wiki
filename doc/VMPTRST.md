VMX INSTRUCTION REFERENCE
<b>VMPTRST</b> — Store Pointer to Virtual-Machine Control Structure
<table>
	<tr>
		<td><b>Opcode/ Instruction</b></td>
		<td><b>Op/En</b></td>
		<td><b>Description</b></td>
	</tr>
	<tr>
		<td>NP 0F C7 /7 VMPTRST m64</td>
		<td>M</td>
		<td>Stores the current VMCS pointer into memory.</td>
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
		<td>M</td>
		<td>ModRM:r/m (w)</td>
		<td>NA</td>
		<td>NA</td>
		<td>NA</td>
	</tr>
</table>


### Description

Stores the current-VMCS pointer into a specified memory address. The operand of this instruction is always 64 bits
and is always in memory.

### Operation

```java
IF (register operand) or (not in VMX operation) or (CR0.PE = 0) or (RFLAGS.VM = 1) or (IA32_EFER.LMA = 1 and CS.L = 0)
    THEN #UD;
ELSIF in VMX non-root operation
    THEN VMexit;
ELSIF CPL > 0
    THEN #GP(0);
    ELSE
        64-bit in-memory destination operand ← current-VMCS pointer;
        VMsucceed;
FI;
```
### Flags Affected

See the operation section and Section 33.2.

### Protected Mode Exceptions

<p>#GP(0)
If the current privilege level is not 0.
If the memory destination operand effective address is outside the CS, DS, ES, FS, or GS
segment limit.
If the DS, ES, FS, or GS register contains an unusable segment.
If the destination operand is located in a read-only data segment or any code segment.
<p>#PF(fault-code)
If a page fault occurs in accessing the memory destination operand.
<p>#SS(0)
If the memory destination operand effective address is outside the SS segment limit.
If the SS register contains an unusable segment.
<p>#UD
If operand is a register.
If not in VMX operation.

### Real-Address Mode Exceptions

<p>#UD
The VMPTRST instruction is not recognized in real-address mode.

### Virtual-8086 Mode Exceptions

<p>#UD
The VMPTRST instruction is not recognized in virtual-8086 mode.

33-19 Vol. 3C
VMX INSTRUCTION REFERENCE

### Compatibility Mode Exceptions

<p>#UD
The VMPTRST instruction is not recognized in compatibility mode.

### 64-Bit Mode Exceptions

<p>#GP(0)
If the current privilege level is not 0.
If the destination operand is in the CS, DS, ES, FS, or GS segments and the memory address
is in a non-canonical form.
<p>#PF(fault-code)
If a page fault occurs in accessing the memory destination operand.
<p>#SS(0)
If the destination operand is in the SS segment and the memory address is in a non-canonical
form.
<p>#UD
If operand is a register.
If not in VMX operation.

33-20 Vol. 3C

 --- 
<p align="right"><i>Source: Intel® 64 and IA-32 Architectures Software Developer's Manual, Combined Volumes (Order Number 325462-091US, March 2026)<br>Generated: 7-6-2026</i></p>
