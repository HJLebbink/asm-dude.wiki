<b>XRESLDTRK</b> — Resume Tracking Load Addresses
<table>
	<tr>
		<td><b>Opcode/ Instruction</b></td>
		<td><b>Op/ En</b></td>
		<td><b>64/32 bit Mode Support</b></td>
		<td><b>CPUID Feature Flag</b></td>
		<td><b>Description</b></td>
	</tr>
	<tr>
		<td>F2 0F 01 E9 XRESLDTRK</td>
		<td>ZO</td>
		<td>V/V</td>
		<td>TSXLDTRK</td>
		<td>Specifies the end of an Intel TSX suspend read address tracking region.</td>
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

The instruction marks the end of an Intel TSX (RTM) suspend load address tracking region. If the instruction is used
inside a suspend load address tracking region it will end the suspend region and all following load addresses will be
added to the transaction read set. If this instruction is used inside an active transaction but not in a suspend region
it will cause transaction abort.

If the instruction is used outside of a transactional region it behaves like a NOP.
®
Chapter 16, “Programming with Intel® Transactional Synchronization Extensions‚” in the Intel 64 and IA-32
®
Architectures Software Developer’s Manual, Volume 1 provides additional information on Intel TSX Suspend Load
Address Tracking.

### Operation


#### XRESLDTRK

```java
IF RTM_ACTIVE = 1:
    IF SUSLDTRK_ACTIVE = 1:
        SUSLDTRK_ACTIVE ← 0
    ELSE:
        RTM_ABORT
ELSE:
    NOP
```
### Flags Affected

None.

### Intel C/C++ Compiler Intrinsic Equivalent
```c
XRESLDTRK void _xresldtrk(void);
```
### SIMD Floating-Point Exceptions

None.

### Other Exceptions

<p>#UD
If CPUID.07H.00H:EDX.TSXLDTRK[16] = 0.
If the LOCK prefix is used.

 --- 
<p align="right"><i>Source: Intel® 64 and IA-32 Architectures Software Developer's Manual, Combined Volumes (Order Number 325462-091US, March 2026)<br>Generated: 7-6-2026</i></p>
