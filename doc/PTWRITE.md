<b>PTWRITE</b> — Write Data to a Processor Trace Packet
<table>
	<tr>
		<td><b>Opcode/ Instruction</b></td>
		<td><b>Op/ En</b></td>
		<td><b>64/32 bit Mode Support</b></td>
		<td><b>CPUID Feature Flag</b></td>
		<td><b>Description</b></td>
	</tr>
	<tr>
		<td>F3 REX.W 0F AE /4 PTWRITE r64/m64</td>
		<td>RM</td>
		<td>V/N.E</td>
		<td>PTWRITE</td>
		<td>Reads the data from r64/m64 to encode into a PTW packet if dependencies are met (see details below).</td>
	</tr>
	<tr>
		<td>F3 0F AE /4 PTWRITE r32/m32</td>
		<td>RM</td>
		<td>V/V</td>
		<td>PTWRITE</td>
		<td>Reads the data from r32/m32 to encode into a PTW packet if dependencies are met (see details below).</td>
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
		<td>RM</td>
		<td>ModRM:rm (r)</td>
		<td>N/A</td>
		<td>N/A</td>
		<td>N/A</td>
	</tr>
</table>


### Description

This instruction reads data in the source operand and sends it to the Intel Processor Trace hardware to be encoded
in a PTW packet if TriggerEn, ContextEn, FilterEn, and PTWEn are all set to 1. For more details on these values, see
®
Intel 64 and IA-32 Architectures Software Developer’s Manual, Volume 3C, Section 36.2.2, “Software Trace
Instrumentation with PTWRITE.” The size of data is 64-bit if using REX.W in 64-bit mode, otherwise 32-bits of data
are copied from the source operand.

Note: The instruction will \#UD if prefix 66H is used.

### Operation

```java
IF (IA32_RTIT_STATUS.TriggerEn & IA32_RTIT_STATUS.ContextEn & IA32_RTIT_STATUS.FilterEn & IA32_RTIT_CTL.PTWEn) = 1
    PTW.PayloadBytes ← Encoded payload size;
    PTW.IP ← IA32_RTIT_CTL.FUPonPTW
    IF IA32_RTIT_CTL.FUPonPTW = 1
        Insert FUP packet with IP of PTWRITE;
    FI;
FI;
```
### Flags Affected

None.

### Protected Mode Exceptions

<p>#GP(0)
If a memory operand effective address is outside the CS, DS, ES, FS or GS segments.
<p>#SS(0)
If a memory operand effective address is outside the SS segment limit.
<p>#PF (fault-code)
For a page fault.
<p>#AC(0)
If an unaligned memory reference is made while the current privilege level is 3 and alignment
checking is enabled.
<p>#UD
If CPUID.14H.00H:EBX.PTWRITE[4] = 0.
If LOCK prefix is used.
If 66H prefix is used.

### Real-Address Mode Exceptions

<p>#GP(0)
If any part of the operand lies outside of the effective address space from 0 to 0FFFFH.
<p>#SS(0)
If a memory operand effective address is outside the SS segment limit.
<p>#UD
If CPUID.14H.00H:EBX.PTWRITE[4] = 0.
If LOCK prefix is used.
If 66H prefix is used.

### Virtual 8086 Mode Exceptions

<p>#GP(0)
If any part of the operand lies outside of the effective address space from 0 to 0FFFFH.
<p>#SS(0)
If a memory operand effective address is outside the SS segment limit.
<p>#PF (fault-code)
For a page fault.
<p>#AC(0)
If an unaligned memory reference is made while alignment checking is enabled.
<p>#UD
If CPUID.14H.00H:EBX.PTWRITE[4] = 0.
If LOCK prefix is used.
If 66H prefix is used.

### Compatibility Mode Exceptions

Same exceptions as in Protected Mode.

### 64-Bit Mode Exceptions

<p>#GP(0)
If the memory address is in a non-canonical form.
<p>#SS(0)
If a memory address referencing the SS segment is in a non-canonical form.
<p>#PF (fault-code)
For a page fault.
<p>#AC(0)
If alignment checking is enabled and an unaligned memory reference is made while the
current privilege level is 3.
<p>#UD
If CPUID.14H.00H:EBX.PTWRITE[4] = 0.
If LOCK prefix is used.
If 66H prefix is used.

 --- 
<p align="right"><i>Source: Intel® 64 and IA-32 Architectures Software Developer's Manual, Combined Volumes (Order Number 325462-091US, March 2026)<br>Generated: 7-6-2026</i></p>
