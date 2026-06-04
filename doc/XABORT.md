<b>XABORT</b> — Transactional Abort
<table>
	<tr>
		<td><b>Opcode/Instruction</b></td>
		<td><b>Op/ En</b></td>
		<td><b>64/32bit Mode Support</b></td>
		<td><b>CPUID Feature Flag</b></td>
		<td><b>Description</b></td>
	</tr>
	<tr>
		<td>C6 F8 ib XABORT imm8</td>
		<td>A</td>
		<td>V/V</td>
		<td>RTM</td>
		<td>Causes an RTM abort if in RTM execution.</td>
	</tr>
</table>


### Instruction Operand Encoding
<table>
	<tr>
		<td><b>Op/En</b></td>
		<td><b>Operand 1</b></td>
		<td><b>Operand2</b></td>
		<td><b>Operand3</b></td>
		<td><b>Operand4</b></td>
	</tr>
	<tr>
		<td>Aimm8</td>
		<td></td>
		<td>N/A</td>
		<td>N/A</td>
		<td>N/A</td>
	</tr>
</table>


### Description

XABORT forces an RTM abort. Following an RTM abort, the logical processor resumes execution at the fallback
address computed through the outermost XBEGIN instruction. The EAX register is updated to reflect an XABORT
instruction caused the abort, and the imm8 argument will be provided in bits 31:24 of EAX.

### Operation


#### XABORT

```java
IF RTM_ACTIVE = 0
    THEN
        Treat as NOP;
    ELSE
        GOTO RTM_ABORT_PROCESSING;
FI;
(* For any RTM abort condition encountered during RTM execution *)
RTM_ABORT_PROCESSING:
    Restore architectural register state;
    Discard memory updates performed in transaction;
    Update EAX with status and XABORT argument;
    RTM_NEST_COUNT← 0;
    RTM_ACTIVE← 0;
    SUSLDTRK_ACTIVE ← 0;
    IF 64-bit Mode
        THEN
            RIP← fallbackRIP;
        ELSE
            EIP ← fallbackEIP;
    FI;
END
```
### Flags Affected
None.

### Intel C/C++ Compiler Intrinsic Equivalent
```c
XABORT void _xabort( unsigned int);
```
### SIMD Floating-Point Exceptions

None.

### Other Exceptions

<p>#UDCPUID.07H.00H:EBX.RTM[11] = 0.
If LOCK prefix is used.

 --- 
<p align="right"><i>Source: Intel® 64 and IA-32 Architectures Software Developer's Manual, Combined Volumes (Order Number 325462-091US, March 2026)<br>Generated: 7-6-2026</i></p>
