<b>SWAPGS</b> — Swap GS Base Register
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
		<td>0F 01 F8</td>
		<td>SWAPGS</td>
		<td>ZO</td>
		<td>Valid</td>
		<td>Invalid</td>
		<td>Exchanges the current GS base register value with the IA32_KERNEL_GS_BASE MSR.</td>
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

SWAPGS exchanges the current GS base register value with the IA32_KERNEL_GS_BASE MSR (MSR address
C0000102H). The SWAPGS instruction is a privileged instruction intended for use by system software.

When using SYSCALL to implement system calls, there is no kernel stack at the OS entry point. Neither is there a
straightforward method to obtain a pointer to kernel structures from which the kernel stack pointer could be read.
Thus, the kernel cannot save general purpose registers or reference memory.

By design, SWAPGS does not require any general purpose registers or memory operands. No registers need to be
saved before using the instruction. SWAPGS exchanges the CPL 0 data pointer from the IA32_KERNEL_GS_BASE
MSR with the GS base register. The kernel can then use the GS prefix on normal memory references to access
kernel data structures. Similarly, when the OS kernel is entered using an interrupt or exception (where the kernel
stack is already set up), SWAPGS can be used to quickly get a pointer to the kernel data structures.

The IA32_KERNEL_GS_BASE MSR itself is only accessible using RDMSR/WRMSR instructions. Those instructions
are only accessible at privilege level 0. The WRMSR instruction ensures that the IA32_KERNEL_GS_BASE MSR
contains a canonical address.

The instruction cannot be executed when FRED transitions are enabled. FRED transitions perform the same swap
when changing the CPL.

### Operation

```java
IF CS.L ≠ 1 (* Not in 64-Bit Mode *) OR CR4.FRED = 1
    THEN
        #UD; FI;
IF CPL ≠ 0
    THEN #GP(0); FI;
tmp ← GS.base;
GS.base ← IA32_KERNEL_GS_BASE;
IA32_KERNEL_GS_BASE ← tmp;
```
### Flags Affected

None.

### Protected Mode Exceptions

<p>#UD
The SWAPGS instruction is not recognized in protected mode.

### Real-Address Mode Exceptions

<p>#UD
The SWAPGS instruction is not recognized in real-address mode.

### Virtual-8086 Mode Exceptions

<p>#UD
The SWAPGS instruction is not recognized in virtual-8086 mode.

### Compatibility Mode Exceptions

<p>#UD
The SWAPGS instruction is not recognized in compatibility mode.

### 64-Bit Mode Exceptions

<p>#GP(0)
If CPL ≠ 0.
<p>#UD
If the LOCK prefix is used.
If CR4.FRED = 1.

 --- 
<p align="right"><i>Source: Intel® 64 and IA-32 Architectures Software Developer's Manual, Combined Volumes (Order Number 325462-091US, March 2026)<br>Generated: 7-6-2026</i></p>
