<b>VCVTTSH2SI</b> — Convert with Truncation Low FP16 Value to a Signed Integer
<table>
	<tr>
		<td><b>Opcode/ Instruction</b></td>
		<td><b>Op/ En</b></td>
		<td><b>64/32 Bit Mode Support<sup>1</sup></b></td>
		<td><b>CPUID Feature Flag</b></td>
		<td><b>Description</b></td>
	</tr>
	<tr>
		<td>EVEX.LLIG.F3.MAP5.W0 2C /r VCVTTSH2SI r32, xmm1/m16 {sae}</td>
		<td>AV/V</td>
		<td>1</td>
		<td>AVX512_FP16 OR AVX10.1</td>
		<td>Convert FP16 value in the low element of xmm1/m16 to a signed doubleword integer and store the result in r32 using truncation.</td>
	</tr>
	<tr>
		<td>EVEX.LLIG.F3.MAP5.W1 2C /r VCVTTSH2SI r64, xmm1/m16 {sae}</td>
		<td>A</td>
		<td>V/N.E.</td>
		<td>AVX512_FP16 OR AVX10.1</td>
		<td>Convert FP16 value in the low element of xmm1/m16 to a signed quadword integer and store the result in r64 using truncation.</td>
	</tr>
</table>

NOTES:
1. Outside of 64b mode, the EVEX.W field is ignored. The instruction behaves as if W=0 was used.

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
		<td>A</td>
		<td>Scalar</td>
		<td>ModRM:reg (w)</td>
		<td>ModRM:r/m (r)</td>
		<td>N/A</td>
		<td>N/A</td>
	</tr>
</table>


### Description

This instruction converts the low FP16 element in the source operand to a signed integer in the destination general
purpose register.

When a conversion is inexact, a truncated (round toward zero) value is returned.

If a converted result exceeds the range limits of signed doubleword integer (in non-64-bit modes or 64-bit mode
with REX.W/VEX.W/EVEX.W=0), the floating-point invalid exception is raised, and if this exception is masked, the
indefinite integer value 80000000H is returned.

If a converted result exceeds the range limits of signed quadword integer (in 64-bit mode and
REX.W/VEX.W/EVEX.W = 1), the floating-point invalid exception is raised, and if this exception is masked, the
indefinite integer value 80000000_00000000H is returned.

### Operation


#### VCVTTSH2SI dest, src

```java
IF 64-mode and OperandSize == 64:
    DEST.qword ← Convert_fp16_to_integer64_truncate(SRC.fp16[0])
ELSE:
    DEST.dword ← Convert_fp16_to_integer32_truncate(SRC.fp16[0])
```
### Intel C/C++ Compiler Intrinsic Equivalent
```c
VCVTTSH2SI int _mm_cvtt_roundsh_i32 (__m128h a, int sae);
VCVTTSH2SI __int64 _mm_cvtt_roundsh_i64 (__m128h a, int sae);
VCVTTSH2SI int _mm_cvttsh_i32 (__m128h a);
VCVTTSH2SI __int64 _mm_cvttsh_i64 (__m128h a);
```
### SIMD Floating-Point Exceptions

Invalid, Precision.

### Other Exceptions

 --- 
<p align="right"><i>Source: Intel® 64 and IA-32 Architectures Software Developer's Manual, Combined Volumes (Order Number 325462-091US, March 2026)<br>Generated: 7-6-2026</i></p>
