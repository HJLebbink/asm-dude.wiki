<b>CPUID</b> — CPU Identification
<table>
	<tr>
		<td><b>Opcode</b></td>
		<td><b>Instruction</b></td>
		<td><b>Op/ En</b></td>
		<td><b>64-Bit Mode</b></td>
		<td><b>Compat/ Leg Mode</b></td>
		<td><b>Description</b></td>
	</tr>
	<tr>
		<td>0F A2</td>
		<td>CPUID</td>
		<td>ZO</td>
		<td>Valid</td>
		<td>Valid</td>
		<td>Returns processor identification and feature information to the EAX, EBX, ECX, and EDX registers, as determined by input entered in EAX and, in some cases, ECX.</td>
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
		<td>ZO</td>
		<td>N/A</td>
		<td>N/A</td>
		<td>N/A</td>
		<td>N/A</td>
	</tr>
</table>


### Description

The ID flag (bit 21) in the EFLAGS register indicates support for the CPUID instruction. If a software procedure can
set and clear this flag, the processor executing the procedure supports the CPUID instruction. This instruction
operates the same in non-64-bit modes and 64-bit mode.
1
CPUID returns processor identification and feature information in the EAX, EBX, ECX, and EDX registers. The
instruction’s output is dependent on the contents of the EAX register upon execution and, in some cases, ECX.
®
Chapter 21, “Processor Identification and Feature Determination,” in Volume 1 of the Intel 64 and IA-32 Architec-tures Software Developer’s Manual provides CPUID leaf information and shows information returned, depending on
the initial value loaded into the EAX and ECX registers.

CPUID can be executed at any privilege level to serialize instruction execution. Serializing instruction execution
guarantees that any modifications to flags, registers, and memory for previous instructions are completed before
the next instruction is fetched and executed. Although the CPUID instruction provides serialization, it is not the
preferred method on newer processors that support the SERIALIZE instruction. See “Serializing Instructions” in
®
Chapter 11 of the Intel 64 and IA-32 Architectures Software Developer’s Manual, Volume 3A for more details.

Execution of CPUID causes a VM exit when executed in VMX non-root operation. See Chapter 27, “Virtual Machine
®
Control Structures,” of the Intel 64 and IA-32 Architectures Software Developer’s Manual, Volume 3C for more
details.

CPUID is not supported in early models of the Intel486 processor or in any IA-32 processor earlier than the
Intel486 processor.

### Operation

```java
IA32_BIOS_SIGN_ID MSR ← Update with installed microcode revision number;
(* Note that for some leaf values in EAX, the subleaf value in ECX is ignored. *)
(* Note that for invalid CPUID leaves and subleaves, the output values returned in EAX, EBX, ECX, and EDX are “Reserved” *)
(* Refer to Volume 1, Chapter 21 for details surrounding CPUID_INFO() *)
(EAX, EBX, ECX, EDX) ← CPUID_INFO(EAX, ECX)
```
### Flags Affected

None.

### Exceptions (All Operating Modes)

<p>#UD
If the LOCK prefix is used.

1. On Intel 64 processors, CPUID clears the high 32 bits of the RAX/RBX/RCX/RDX registers in all modes.
In earlier IA-32 processors that do not support the CPUID instruction, execution of the instruction results in an invalid opcode (\#UD) exception being generated.

 --- 
<p align="right"><i>Source: Intel® 64 and IA-32 Architectures Software Developer's Manual, Combined Volumes (Order Number 325462-091US, March 2026)<br>Generated: 7-6-2026</i></p>
