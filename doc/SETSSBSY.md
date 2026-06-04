<b>SETSSBSY</b> — Mark Shadow Stack Busy
<table>
	<tr>
		<td><b>Opcode/ Instruction</b></td>
		<td><b>Op/ En</b></td>
		<td><b>64/32 bit Mode Support</b></td>
		<td><b>CPUID Feature Flag</b></td>
		<td><b>Description</b></td>
	</tr>
	<tr>
		<td>F3 0F 01 E8 SETSSBSY</td>
		<td>ZO</td>
		<td>V/V</td>
		<td>CET_SS</td>
		<td>Set busy flag in supervisor shadow stack token reference by IA32_PL0_SSP.</td>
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

The SETSSBSY instruction verifies the presence of a non-busy supervisor shadow stack token at the address in the
IA32_PL0_SSP MSR and marks it busy. Following successful execution of the instruction, the SSP is set to the value
of the IA32_PL0_SSP MSR.

This instruction cannot be executed when FRED transitions are enabled. FRED transitions do not use supervisor
shadow stack tokens.

### Operation

```java
IF CR4.CET = 0 OR CR4.FRED = 1
    THEN #UD; FI;
IF IA32_S_CET.SH_STK_EN = 0
    THEN #UD; FI;
IF CPL > 0
    THEN GP(0); FI;
SSP_LA = IA32_PL0_SSP
If SSP_LA not aligned to 8 bytes
    THEN #GP(0); FI;
expected_token_value = SSP_LA
                            (* busy bit must not be set *)
new_token_value          = SSP_LA | BUSY_BIT
                            (* set busy bit; bit position 0 *)
IF shadow_stack_lock_cmpxchg8B(SSP_LA, new_token_value, expected_token_value) != expected_token_value
    THEN #CP(SETSSBSY); FI;
SSP = SSP_LA
```
### Flags Affected

None.

### C/C++ Compiler Intrinsic Equivalent
```c
SETSSBSYvoid _setssbsy(void);
```
### Protected Mode Exceptions

<p>#UD
If the LOCK prefix is used.
If CR4.CET = 0.
IF IA32_S_CET.SH_STK_EN = 0.
<p>#GP(0)
If IA32_PL0_SSP not aligned to 8 bytes.
If CPL is not 0.
<p>#CP(setssbsy)
If busy bit in token is set.
If the address in token is not below 4 GBytes.
<p>#PF(fault-code)
If a page fault occurs.

### Real-Address Mode Exceptions

<p>#UD
The SETSSBSY instruction is not recognized in real-address mode.

### Virtual-8086 Mode Exceptions

<p>#UD
The SETSSBSY instruction is not recognized in virtual-8086 mode.

### Compatibility Mode Exceptions

<p>#UD
If the LOCK prefix is used.
If CR4.CET = 0.
IF IA32_S_CET.SH_STK_EN = 0.
If CR4.FRED = 1.
<p>#GP(0)
If IA32_PL0_SSP not aligned to 8 bytes.
If CPL is not 0.
<p>#CP(setssbsy)
If busy bit in token is set.
If the address in token is not below 4 GBytes.
<p>#PF(fault-code)
If a page fault occurs.

### 64-Bit Mode Exceptions

Same as compatibility mode exceptions (except there is no check on the token address).

 --- 
<p align="right"><i>Source: Intel® 64 and IA-32 Architectures Software Developer's Manual, Combined Volumes (Order Number 325462-091US, March 2026)<br>Generated: 7-6-2026</i></p>
