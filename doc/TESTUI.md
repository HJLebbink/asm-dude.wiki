<b>TESTUI</b> — Determine User Interrupt Flag
<table>
	<tr>
		<td><b>Opcode/ Instruction</b></td>
		<td><b>Op/ En</b></td>
		<td><b>64/32 bit Mode Support</b></td>
		<td><b>CPUID Feature Flag</b></td>
		<td><b>Description</b></td>
	</tr>
	<tr>
		<td>F3 0F 01 ED TESTUI</td>
		<td>ZO</td>
		<td>V/I</td>
		<td>UINTR</td>
		<td>Copies the current value of UIF into EFLAGS.CF.</td>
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


### Operation

```java
CF ← UIF;
ZF ← AF ← OF ← PF ← SF ← 0;
```
### Flags Affected
The ZF, OF, AF, PF, SF flags are cleared and the CF flags to the value of the user interrupt flag.

### Protected Mode Exceptions

<p>#UD
The TESTUI instruction is not recognized in protected mode.

### Real-Address Mode Exceptions

<p>#UD
The TESTUI instruction is not recognized in real-address mode.

### Virtual-8086 Mode Exceptions

<p>#UD
The TESTUI instruction is not recognized in virtual-8086 mode.

### Compatibility Mode Exceptions

<p>#UD
The TESTUI instruction is not recognized in compatibility mode.

### 64-Bit Mode Exceptions

<p>#UD
If the LOCK prefix is used.
If executed inside an enclave.
If CR4.UINTR = 0.
If CPUID.07H.00H:EDX.UINTR[5] = 0.

 --- 
<p align="right"><i>Source: Intel® 64 and IA-32 Architectures Software Developer's Manual, Combined Volumes (Order Number 325462-091US, March 2026)<br>Generated: 7-6-2026</i></p>
