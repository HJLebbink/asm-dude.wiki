<b>RDSEED</b> — Read Random SEED
<table>
	<tr>
		<td><b>Opcode/ Instruction</b></td>
		<td><b>Op/ En</b></td>
		<td><b>64/32 bit Mode Support</b></td>
		<td><b>CPUID Feature Flag</b></td>
		<td><b>Description</b></td>
	</tr>
	<tr>
		<td>NFx 0F C7 /7 RDSEED r16</td>
		<td>M</td>
		<td>V/V</td>
		<td>RDSEED</td>
		<td>Read a 16-bit NIST SP800-90B & C compliant random value and store in the destination register.</td>
	</tr>
	<tr>
		<td>NFx 0F C7 /7 RDSEED r32</td>
		<td>M</td>
		<td>V/V</td>
		<td>RDSEED</td>
		<td>Read a 32-bit NIST SP800-90B & C compliant random value and store in the destination register.</td>
	</tr>
	<tr>
		<td>NFx REX.W + 0F C7 /7 RDSEED r64</td>
		<td>M</td>
		<td>V/I</td>
		<td>RDSEED</td>
		<td>Read a 64-bit NIST SP800-90B & C compliant random value and store in the destination register.</td>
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
		<td>ModRM:r/m (w)</td>
		<td>N/A</td>
		<td>N/A</td>
		<td>N/A</td>
	</tr>
</table>


### Description

Loads a hardware generated random value and store it in the destination register. The random value is generated
from an Enhanced NRBG (Non Deterministic Random Bit Generator) that is compliant to NIST SP800-90B and NIST

size and operating mode. The Carry Flag indicates whether a random value is available at the time the instruction
is executed. CF=1 indicates that the data in the destination is valid. Otherwise CF=0 and the data in the destination
operand will be returned as zeros for the specified width. All other flags are forced to 0 in either situation. Software
must check the state of CF=1 for determining if a valid random seed value has been returned, otherwise it is
expected to loop and retry execution of RDSEED (see Section 1.2).

The RDSEED instruction is available at all privilege levels. The RDSEED instruction executes normally either inside
or outside a transaction region.

In 64-bit mode, the instruction's default operand size is 32 bits. Using a REX prefix in the form of REX.B permits
access to additional registers (R8-R15). Using a REX prefix in the form of REX.W promotes operation to 64 bit operands. See the summary chart at the beginning of this section for encoding data and limits.

### Operation

```java
IF HW_NRND_GEN.ready = 1
    THEN
        CASE of
            operand size is 64: DEST[63:0] ← HW_NRND_GEN.data;
            operand size is 32: DEST[31:0] ← HW_NRND_GEN.data;
            operand size is 16: DEST[15:0] ← HW_NRND_GEN.data;
        ESAC;
        CF ← 1;
    ELSE
        CASE of
            operand size is 64: DEST[63:0] ← 0;
            operand size is 32: DEST[31:0] ← 0;
            operand size is 16: DEST[15:0] ← 0;
        ESAC;
        CF ← 0;
FI;
OF, SF, ZF, AF, PF ← 0;
```

### Flags Affected

The CF flag is set according to the result (see the “Operation” section above). The OF, SF, ZF, AF, and PF flags are
set to 0.

### C/C++ Compiler Intrinsic Equivalent
```c
RDSEED int _rdseed16_step( unsigned short * );
RDSEED int _rdseed32_step( unsigned int * );
RDSEED int _rdseed64_step( unsigned __int64 *);
```
### Protected Mode Exceptions

<p>#UD
If the LOCK prefix is used.
If CPUID.07H.00H:EBX.RDSEED[18] = 0.

### Real-Address Mode Exceptions

<p>#UD
If the LOCK prefix is used.
If CPUID.07H.00H:EBX.RDSEED[18] = 0.

### Virtual-8086 Mode Exceptions

<p>#UD
If the LOCK prefix is used.
If CPUID.07H.00H:EBX.RDSEED[18] = 0.

### Compatibility Mode Exceptions

<p>#UD
If the LOCK prefix is used.
If CPUID.07H.00H:EBX.RDSEED[18] = 0.

### 64-Bit Mode Exceptions

<p>#UD
If the LOCK prefix is used.
If CPUID.07H.00H:EBX.RDSEED[18] = 0.

 --- 
<p align="right"><i>Source: Intel® 64 and IA-32 Architectures Software Developer's Manual, Combined Volumes (Order Number 325462-091US, March 2026)<br>Generated: 7-6-2026</i></p>
