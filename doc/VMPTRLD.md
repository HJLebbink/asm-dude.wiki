VMX INSTRUCTION REFERENCE
<b>VMPTRLD</b> — Load Pointer to Virtual-Machine Control Structure
<table>
	<tr>
		<td><b>Opcode/ Instruction</b></td>
		<td><b>Op/En</b></td>
		<td><b>Description</b></td>
	</tr>
	<tr>
		<td>NP 0F C7 /6 VMPTRLD m64</td>
		<td>M</td>
		<td>Loads the current VMCS pointer from memory.</td>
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
		<td>ModRM:r/m (r)</td>
		<td>NA</td>
		<td>NA</td>
		<td>NA</td>
	</tr>
</table>


### Description

Marks the current-VMCS pointer valid and loads it with the physical address in the instruction operand. The instruction fails if its operand is not properly aligned, sets unsupported physical-address bits, or is equal to the VMXON
pointer. In addition, the instruction fails if the 32 bits in memory referenced by the operand do not match the VMCS
1
revision identifier supported by this processor.

The operand of this instruction is always 64 bits and is always in memory.

### Operation

```java
IF (register operand) or (not in VMX operation) or (CR0.PE = 0) or (RFLAGS.VM = 1) or (IA32_EFER.LMA = 1 and CS.L = 0)
    THEN #UD;
ELSIF in VMX non-root operation
    THEN VMexit;
ELSIF CPL > 0
    THEN #GP(0);
    ELSE
        addr ← contents of 64-bit in-memory source operand;
        IF addr is not 4KB-aligned OR
                            2,3
        addr sets any bits beyond the physical-address width
            THEN VMfail(VMPTRLD with invalid physical address);
        ELSIF addr = VMXON pointer
            THEN VMfail(VMPTRLD with VMXON pointer);
            ELSE
                rev ← 32 bits located at physical address addr;
                IF rev[30:0] ≠ VMCS revision identifier supported by processor OR
                rev[31] = 1 AND processor does not support 1-setting of “VMCS shadowing”
                    THEN VMfail(VMPTRLD with incorrect VMCS revision identifier);
                    ELSE
                        current-VMCS pointer ← addr;
                        VMsucceed;
                FI;
        FI;
1. Software should consult the VMX capability MSR VMX_BASIC to discover the VMCS revision identifier supported by this processor
    (see Appendix A, “VMX Capability Reporting Facility”).
2. If IA32_VMX_BASIC[48] is read as 1, VMfail occurs if addr sets any bits in the range 63:32; see Appendix A.1.
3. Usually, the processor’s physical-address width is the value enumerated in CPUID.80000008H:EAX[7:0] (at most 52). If
    IA32_TME_ACTIVATE[0] = 1 (indicating that TME has been configured), the width is reduced by the value of IA32_TME_ACTI-
    VATE[39:36] when a logical processor is outside secure arbitration mode (SEAM; see Chapter 35); the value is not reduced in SEAM.
    IA32_TME_ACTIVATE[39:36] is the number of physical-address bits reserved to encode TDX-private key identifiers. This number is
    never greater than IA32_TME_ACTIVATE[35:32], which is the number physical-address bits used for key identifiers generally.
                            33-17 Vol. 3C
```
```java
VMX INSTRUCTION REFERENCE
FI;
```
### Flags Affected

See the operation section and Section 33.2.

### Protected Mode Exceptions

<p>#GP(0)
If the current privilege level is not 0.
If the memory source operand effective address is outside the CS, DS, ES, FS, or GS segment
limit.
If the DS, ES, FS, or GS register contains an unusable segment.
If the source operand is located in an execute-only code segment.
<p>#PF(fault-code)
If a page fault occurs in accessing the memory source operand.
<p>#SS(0)
If the memory source operand effective address is outside the SS segment limit.
If the SS register contains an unusable segment.
<p>#UD
If operand is a register.
If not in VMX operation.

### Real-Address Mode Exceptions

<p>#UD
The VMPTRLD instruction is not recognized in real-address mode.

### Virtual-8086 Mode Exceptions

<p>#UD
The VMPTRLD instruction is not recognized in virtual-8086 mode.

### Compatibility Mode Exceptions

<p>#UD
The VMPTRLD instruction is not recognized in compatibility mode.

### 64-Bit Mode Exceptions

<p>#GP(0)
If the current privilege level is not 0.
If the source operand is in the CS, DS, ES, FS, or GS segments and the memory address is in
a non-canonical form.
<p>#PF(fault-code)
If a page fault occurs in accessing the memory source operand.
<p>#SS(0)
If the source operand is in the SS segment and the memory address is in a non-canonical
form.
<p>#UD
If operand is a register.
If not in VMX operation.

33-18 Vol. 3C

 --- 
<p align="right"><i>Source: Intel® 64 and IA-32 Architectures Software Developer's Manual, Combined Volumes (Order Number 325462-091US, March 2026)<br>Generated: 7-6-2026</i></p>
