<b>WRUSSD / WRUSSQ</b> — Write to User Shadow Stack
<table>
	<tr>
		<td><b>Opcode/ Instruction</b></td>
		<td><b>Op/ En</b></td>
		<td><b>64/32 bit Mode Support</b></td>
		<td><b>CPUID Feature Flag</b></td>
		<td><b>Description</b></td>
	</tr>
	<tr>
		<td>66 0F 38 F5 !(11):rrr:bbb WRUSSD m32, r32</td>
		<td>MR</td>
		<td>V/V</td>
		<td>CET_SS</td>
		<td>Write 4 bytes to shadow stack.</td>
	</tr>
	<tr>
		<td>66 REX.W 0F 38 F5 !(11):rrr:bbb WRUSSQ m64, r64</td>
		<td>MR</td>
		<td>V/N.E.</td>
		<td>CET_SS</td>
		<td>Write 8 bytes to shadow stack.</td>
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
		<td>MR</td>
		<td>ModRM:r/m (w)</td>
		<td>ModRM:reg (r)</td>
		<td>N/A</td>
		<td>N/A</td>
	</tr>
</table>


### Description

Writes bytes in register source to a user shadow stack pag.

### Operation

```java
IF CR4.CET = 0
    THEN #UD; FI;
IF CPL > 0
    THEN #GP(0); FI;
DEST_LA = Linear_Address(mem operand)
IF (operand size is 64 bit)
    THEN
        (* Destination not 8B aligned *)
        IF DEST_LA[2:0]
            THEN GP(0); FI;
        Shadow_stack_store 8 bytes of SRC to DEST_LA as user-mode access;
    ELSE
        (* Destination not 4B aligned *)
        IF DEST_LA[1:0]
            THEN GP(0); FI;
        Shadow_stack_store 4 bytes of SRC[31:0] to DEST_LA as user-mode access;
FI;
```
### Flags Affected

None.

### C/C++ Compiler Intrinsic Equivalent
```c
WRUSSD void _wrussd(__int32, void *);
WRUSSQ void _wrussq(__int64, void *);
```

### Protected Mode Exceptions

<p>#UD
If the LOCK prefix is used.
If CR4.CET = 0.
<p>#GP(0)
If a memory operand effective address is outside the CS, DS, ES, FS, or GS segment limit.
If destination is located in a non-writeable segment.
If the DS, ES, FS, or GS register is used to access memory and it contains a NULL segment
selector.
If linear address of destination is not 4 byte aligned.
If CPL is not 0.
<p>#SS(0)
If a memory operand effective address is outside the SS segment limit.
<p>#PF(fault-code)
If destination is not a user shadow stack.
Other terminal and non-terminal faults.

### Real-Address Mode Exceptions

<p>#UD
The WRUSS instruction is not recognized in real-address mode.

### Virtual-8086 Mode Exceptions

<p>#UD
The WRUSS instruction is not recognized in virtual-8086 mode.

### Compatibility Mode Exceptions

<p>#UD
If the LOCK prefix is used.
If CR4.CET = 0.
<p>#GP(0)
If a memory address is in a non-canonical form.
If linear address of destination is not 4 byte aligned.
If CPL is not 0.
<p>#SS(0)
If a memory address referencing the SS segment is in a non-canonical form.
<p>#PF(fault-code)
If destination is not a user shadow stack.
Other terminal and non-terminal faults.

### 64-Bit Mode Exceptions

<p>#UD
If the LOCK prefix is used.
If CR4.CET = 0.
<p>#GP(0)
If a memory address is in a non-canonical form.
If linear address of destination is not 4 byte aligned.
If CPL is not 0.
<p>#PF(fault-code)
If destination is not a user shadow stack.
Other terminal and non-terminal faults.

 --- 
<p align="right"><i>Source: Intel® 64 and IA-32 Architectures Software Developer's Manual, Combined Volumes (Order Number 325462-091US, March 2026)<br>Generated: 7-6-2026</i></p>
