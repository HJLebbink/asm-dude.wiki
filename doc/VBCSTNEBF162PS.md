<b>VBCSTNEBF162PS</b> — Load BF16 Element and Convert to FP32 Element with Broadcast
<table>
	<tr>
		<td><b>Opcode/ Instruction</b></td>
		<td><b>Op/ En</b></td>
		<td><b>64/32 bit Mode Support</b></td>
		<td><b>CPUID Feature Flag</b></td>
		<td><b>Description</b></td>
	</tr>
	<tr>
		<td>VEX.128.F3.0F38.W0 B1 !(11):rrr:bbb VBCSTNEBF162PS xmm1, m16</td>
		<td>AV/V</td>
		<td></td>
		<td>AVX_NE_ CONVERT</td>
		<td>Load one BF16 floating-point element from m16, convert to FP32 and store result in xmm1.</td>
	</tr>
	<tr>
		<td>VEX.256.F3.0F38.W0 B1 !(11):rrr:bbb VBCSTNEBF162PS ymm1, m16</td>
		<td>AV/V</td>
		<td></td>
		<td>AVX_NE_ CONVERT</td>
		<td>Load one BF16 floating-point element from m16, convert to FP32 and store result in ymm1.</td>
	</tr>
</table>


### Instruction Operand Encoding
<table>
	<tr>
		<td><b>Op/En</b></td>
		<td><b>Tuple Type</b></td>
		<td><b>Operand 1</b></td>
		<td><b>Operand 2</b></td>
		<td><b>Operand 3</b></td>
		<td><b>Operand 4</b></td>
	</tr>
	<tr>
		<td>A</td>
		<td>N/A</td>
		<td>ModRM:reg (w)</td>
		<td>ModRM:r/m (r)</td>
		<td>N/A</td>
		<td>N/A</td>
	</tr>
</table>


### Description

This instruction loads one BF16 element from memory, converts it to FP32, and broadcasts it to a SIMD register.

This instruction does not generate floating-point exceptions and does not consult or update MXCSR.

Since any BF16 number can be represented in FP32, the conversion result is exact and no rounding is needed.

### Operation


#### VBCSTNEBF162PS dest, src (VEX encoded version)

```java
VL = (128, 256)
KL = VL/32
FOR i in range(0, KL):
    tmp.dword[i].word[0] = src.word[0] // reads 16b from memory
FOR i in range(0, KL):
    dest.dword[i] = make_fp32(TMP.dword[i].word[0])
```
### Flags Affected

None.

### Intel C/C++ Compiler Intrinsic Equivalent
```c
VBCSTNEBF162PS __m128 _mm_bcstnebf16_ps (const __bf16* __A);
VBCSTNEBF162PS __m256 _mm256_bcstnebf16_ps (const __bf16* __A);
```
### SIMD Floating-Point Exceptions

None.

### Other Exceptions

See Table 2-22, “Type 5 Class Exception Conditions.”

 --- 
<p align="right"><i>Source: Intel® 64 and IA-32 Architectures Software Developer's Manual, Combined Volumes (Order Number 325462-091US, March 2026)<br>Generated: 7-6-2026</i></p>
