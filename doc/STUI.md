<b>STUI</b> — Set User Interrupt Flag
<table>
	<tr>
		<td><b>Opcode/ Instruction</b></td>
		<td><b>Op/ En</b></td>
		<td><b>64/32 bit Mode Support</b></td>
		<td><b>CPUID Feature Flag</b></td>
		<td><b>Description</b></td>
	</tr>
	<tr>
		<td>F3 0F 01 EF STUI</td>
		<td>ZO</td>
		<td>V/I</td>
		<td>UINTR</td>
		<td>Set user interrupt flag.</td>
	</tr>
</table>


### Instruction Operand Encoding
<table>
	<tr>
		<td><b>Op/En</b></td>
		<td><b>Tuple</b></td>
		<td><b>Operand 1</b></td>
		<td><b>Operand 2</b></td>
		<td><b>Operand 3</b></td>
		<td><b>Operand 4</b></td>
	</tr>
	<tr>
		<td>ZO</td>
		<td>N/A</td>
		<td>N/A</td>
		<td>N/A</td>
		<td>N/A</td>
		<td>N/A</td>
	</tr>
</table>


### Description

STUI sets the user interrupt flag (UIF). Its effect takes place immediately; a user interrupt may be delivered on the
instruction boundary following STUI. (This is in contrast with STI, whose effect is delayed by one instruction).

An execution of STUI inside a transactional region causes a transactional abort; the abort loads EAX as it would
have had it been due to an execution of STI.

### Operation

```java
UIF ← 1;
```
### Flags Affected

None.

### Protected Mode Exceptions

<p>#UD
The STUI instruction is not recognized in protected mode.

### Real-Address Mode Exceptions

<p>#UD
The STUI instruction is not recognized in real-address mode.

### Virtual-8086 Mode Exceptions

<p>#UD
The STUI instruction is not recognized in virtual-8086 mode.

### Compatibility Mode Exceptions

<p>#UD
The STUI instruction is not recognized in compatibility mode.

### 64-Bit Mode Exceptions

<p>#UD
If the LOCK prefix is used.
If executed inside an enclave.
If CR4.UINTR = 0.
If CPUID.07H.00H:EDX.UINTR[5] = 0.

 --- 
<p align="right"><i>Source: Intel® 64 and IA-32 Architectures Software Developer's Manual, Combined Volumes (Order Number 325462-091US, March 2026)<br>Generated: 7-6-2026</i></p>
