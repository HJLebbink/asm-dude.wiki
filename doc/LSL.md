<b>LSL</b> — Load Segment Limit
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
		<td>0F 03 /r</td>
		<td>LSL r16, r16/m16<sup>1</sup></td>
		<td>RM</td>
		<td>Valid</td>
		<td>Valid</td>
		<td>Load segment limit from specified descriptor.</td>
	</tr>
	<tr>
		<td>0F 03 /r</td>
		<td>LSL r32, r32/m16<sup>1</sup></td>
		<td>RM</td>
		<td>Valid</td>
		<td>Valid</td>
		<td>Load segment limit from specified descriptor.</td>
	</tr>
	<tr>
		<td>REX.W + 0F 03 /r</td>
		<td>LSL r64, r32/m16<sup>1</sup></td>
		<td>RM</td>
		<td>Valid</td>
		<td>Valid</td>
		<td>Load segment limit from specified descriptor.</td>
	</tr>
</table>

NOTES:
1. Regardless of operand size, only bits 15:0 of a register operand are used. Other bits are ignored.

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
		<td>RM</td>
		<td>ModRM:reg (w)</td>
		<td>ModRM:r/m (r)</td>
		<td>N/A</td>
		<td>N/A</td>
	</tr>
</table>


### Description

Loads the segment limit from the segment descriptor (see below) specified with the second operand (source
operand) into the first operand (destination operand) and sets the ZF flag in the EFLAGS register. The source
operand (which can be a register or a memory location) contains the segment selector for the segment descriptor
being accessed. If the source operand is a memory address, only 16 bits of data are accessed. The destination
operand is a general-purpose register.

The processor performs access checks as part of the loading process. Once loaded in the destination register, software can compare the segment limit with the offset of a pointer.

The segment limit is a 20-bit value contained in bytes 0 and 1 and in the first 4 bits of byte 6 of the segment
descriptor. If the descriptor has a byte granular segment limit (the granularity flag is set to 0), the destination
operand is loaded with a byte granular value (byte limit) as read from the descriptor. If the descriptor has a page
granular segment limit (the granularity flag is set to 1), the LSL instruction will translate the page granular limit
(page limit) into a byte limit before loading it into the destination operand. The translation is performed by shifting
the 20-bit “raw” limit left 12 bits and filling the low-order 12 bits with 1s.

When the operand size is 16 bits, a valid 32-bit byte limit is computed; however, the upper 16 bits are truncated
and only the low-order 16 bits are loaded into the destination operand; the upper bits of the destination are
unmodified. When the operand size is 32 bits, the 32-bit byte limit is loaded into the destination operand; the
upper bits of the destination are cleared. When the operand is 64 bits, the 32-bit byte limit is zero-extended to 64
bits and loaded into the destination operand. (The behavior with 32-bit and 64-bit operand sizes is identical.)

This instruction performs the following checks before it loads the segment limit into the destination register:

 * Checks that the segment selector is not NULL.

 * Checks that the segment selector points to a descriptor that is within the limits of the GDT or LDT being
accessed

 * Checks that the descriptor type is valid for this instruction. All code and data segment descriptors are valid for
(can be accessed with) the LSL instruction. The valid special segment and gate descriptor types are given in the
Table 3-59.

 * If the segment is not a conforming code segment, the instruction checks that the specified segment descriptor
is visible at the CPL (that is, if the CPL and the RPL of the segment selector are less than or equal to the DPL of
the segment selector).

If the segment descriptor cannot be accessed or is an invalid type for the instruction, the ZF flag is cleared and no
value is loaded in the destination operand.

### Flags Affected

The ZF flag is set to 1 if the segment limit is loaded successfully; otherwise, it is set to 0. The CF, OF, SF, AF, and PF
flags are not modified.

### Protected Mode Exceptions

<p>#GP(0)
If a memory operand effective address is outside the CS, DS, ES, FS, or GS segment limit.
If the DS, ES, FS, or GS register is used to access memory and it contains a NULL segment
selector.
<p>#SS(0)
If a memory operand effective address is outside the SS segment limit.
<p>#PF(fault-code)
If a page fault occurs.
<p>#AC(0)
If alignment checking is enabled and the memory operand effective address is unaligned while
the current privilege level is 3.
<p>#UD
If the LOCK prefix is used.

### Real-Address Mode Exceptions

<p>#UD
The LSL instruction cannot be executed in real-address mode.

### Virtual-8086 Mode Exceptions

<p>#UD
The LSL instruction cannot be executed in virtual-8086 mode.

### Compatibility Mode Exceptions

Same exceptions as in protected mode.

### 64-Bit Mode Exceptions

<p>#SS(0)
If the memory operand effective address referencing the SS segment is in a non-canonical
form.
<p>#GP(0)
If the memory operand effective address is in a non-canonical form.
<p>#PF(fault-code)
If a page fault occurs.
<p>#AC(0)
If alignment checking is enabled and the memory operand effective address is unaligned while
the current privilege level is 3.
<p>#UD
If the LOCK prefix is used.

 --- 
<p align="right"><i>Source: Intel® 64 and IA-32 Architectures Software Developer's Manual, Combined Volumes (Order Number 325462-091US, March 2026)<br>Generated: 7-6-2026</i></p>
