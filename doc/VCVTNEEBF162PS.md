<b>VCVTNEEBF162PS</b> — Convert Even Elements of Packed BF16 Values to FP32 Values
<table>
	<tr>
		<td><b>Opcode/ Instruction</b></td>
		<td><b>Op/ En</b></td>
		<td><b>64/32 bit Mode Support</b></td>
		<td><b>CPUID Feature Flag</b></td>
		<td><b>Description</b></td>
	</tr>
	<tr>
		<td>VEX.128.F3.0F38.W0 B0 !(11):rrr:bbb VCVTNEEBF162PS xmm1, m128</td>
		<td>AV/V</td>
		<td></td>
		<td>AVX_NE_ CONVERT</td>
		<td>Convert even elements of packed BF16 values from m128 to FP32 values and store in xmm1.</td>
	</tr>
	<tr>
		<td>VEX.256.F3.0F38.W0 B0 !(11):rrr:bbb VCVTNEEBF162PS ymm1, m256</td>
		<td>AV/V</td>
		<td></td>
		<td>AVX_NE_ CONVERT</td>
		<td>Convert even elements of packed BF16 values from m256 to FP32 values and store in ymm1.</td>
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

This instruction loads packed BF16 elements from memory, converts the even elements to FP32, and writes the
result to the destination SIMD register.

This instruction does not generate floating-point exceptions and does not consult or update MXCSR.

Since any BF16 number can be represented in FP32, the conversion result is exact and no rounding is needed.

### Operation


#### VCVTNEEBF162PS dest, src (VEX encoded version)

```java
VL = (128, 256)
KL = VL/32
FOR i in range(0, KL):
    dest.dword[i] = make_fp32(src.dword[i].word[0])
```
### Flags Affected

None.

### Intel C/C++ Compiler Intrinsic Equivalent
```c
VCVTNEEBF162PS __m128 _mm_cvtneebf16_ps (const __m128bh* __A);
VCVTNEEBF162PS __m256 _mm256_cvtneebf16_ps (const __m256bh* __A);
```
### SIMD Floating-Point Exceptions

None.

### Other Exceptions

See Table 2-21, “Type 4 Class Exception Conditions.”

 --- 
<p align="right"><i>Source: Intel® 64 and IA-32 Architectures Software Developer's Manual, Combined Volumes (Order Number 325462-091US, March 2026)<br>Generated: 7-6-2026</i></p>
