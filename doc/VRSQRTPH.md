<b>VRSQRTPH</b> — Compute Reciprocals of Square Roots of Packed FP16 Values
<table>
	<tr>
		<td><b>Opcode/ Instruction</b></td>
		<td><b>Op/ En</b></td>
		<td><b>64/32 bit Mode Support</b></td>
		<td><b>CPUID Feature Flag</b></td>
		<td><b>Description</b></td>
	</tr>
	<tr>
		<td>EVEX.128.66.MAP6.W0 4E /r VRSQRTPH xmm1{k1}{z}, xmm2/m128/m16bcst</td>
		<td>A</td>
		<td>V/V</td>
		<td>(AVX512_FP16 AND AVX512VL) OR AVX10.1</td>
		<td>Compute the approximate reciprocals of the square roots of packed FP16 values in xmm2/m128/m16bcst and store the result in xmm1 subject to writemask k1.</td>
	</tr>
	<tr>
		<td>EVEX.256.66.MAP6.W0 4E /r VRSQRTPH ymm1{k1}{z}, ymm2/m256/m16bcst</td>
		<td>A</td>
		<td>V/V</td>
		<td>(AVX512_FP16 AND AVX512VL) OR AVX10.1</td>
		<td>Compute the approximate reciprocals of the square roots of packed FP16 values in ymm2/m256/m16bcst and store the result in ymm1 subject to writemask k1.</td>
	</tr>
	<tr>
		<td>EVEX.512.66.MAP6.W0 4E /r VRSQRTPH zmm1{k1}{z}, zmm2/m512/m16bcst</td>
		<td>A</td>
		<td>V/V</td>
		<td>AVX512_FP16 OR AVX10.1</td>
		<td>Compute the approximate reciprocals of the square roots of packed FP16 values in zmm2/m512/m16bcst and store the result in zmm1 subject to writemask k1.</td>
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
		<td>A</td>
		<td>Full</td>
		<td>ModRM:reg (w)</td>
		<td>ModRM:r/m (r)</td>
		<td>N/A</td>
		<td>N/A</td>
	</tr>
</table>


### Description

This instruction performs a SIMD computation of the approximate reciprocals square-root of 8/16/32 packed FP16
floating-point values in the source operand (the second operand) and stores the packed FP16 floating-point results
in the destination operand.
−11
−14
+ 2
. For special cases, see Table 5-36.
The maximum relative error for this approximation is less than 2
The destination elements are updated according to the writemask.

Table 5-36.  VRSQRTPH/VRSQRTSH Special Cases
<table>
	<tr>
		<td><b>Input value</b></td>
		<td><b>Reset Value</b></td>
		<td><b>Comments</b></td>
	</tr>
	<tr>
		<td>Any denormal −2n</td>
		<td>Normal n</td>
		<td>Cannot generate overflow</td>
	</tr>
	<tr>
		<td>−2n X = 2</td>
		<td>n 2</td>
		<td></td>
	</tr>
	<tr>
		<td>X < 0</td>
		<td>QNaN_Indefinite</td>
		<td>Including −∞</td>
	</tr>
	<tr>
		<td>X = −0</td>
		<td>−∞</td>
		<td></td>
	</tr>
	<tr>
		<td>X = +0</td>
		<td>+∞</td>
		<td></td>
	</tr>
	<tr>
		<td>X = +∞</td>
		<td>+0</td>
		<td></td>
	</tr>
</table>


### Operation


#### VRSQRTPH dest{k1}, src

```java
VL = 128, 256 or 512
KL ← VL/16
FOR i ← 0 to KL-1:
    IF k1[i] or *no writemask*:
        IF SRC is memory and (EVEX.b = 1):
            tsrc ← src.fp16[0]
        ELSE:
            tsrc ← src.fp16[i]
        DEST.fp16[i] ← APPROXIMATE(1.0 / SQRT(tsrc) )
    ELSE IF *zeroing*:
        DEST.fp16[i] ← 0
    //else DEST.fp16[i] remains unchanged
```
### Intel C/C++ Compiler Intrinsic Equivalent
```c
VRSQRTPH __m128h _mm_mask_rsqrt_ph (__m128h src, __mmask8 k, __m128h a);
VRSQRTPH __m128h _mm_maskz_rsqrt_ph (__mmask8 k, __m128h a);
VRSQRTPH __m128h _mm_rsqrt_ph (__m128h a);
VRSQRTPH __m256h _mm256_mask_rsqrt_ph (__m256h src, __mmask16 k, __m256h a);
VRSQRTPH __m256h _mm256_maskz_rsqrt_ph (__mmask16 k, __m256h a);
VRSQRTPH __m256h _mm256_rsqrt_ph (__m256h a);
VRSQRTPH __m512h _mm512_mask_rsqrt_ph (__m512h src, __mmask32 k, __m512h a);
VRSQRTPH __m512h _mm512_maskz_rsqrt_ph (__mmask32 k, __m512h a);
VRSQRTPH __m512h _mm512_rsqrt_ph (__m512h a);
```
### SIMD Floating-Point Exceptions

None.

### Other Exceptions

 --- 
<p align="right"><i>Source: Intel® 64 and IA-32 Architectures Software Developer's Manual, Combined Volumes (Order Number 325462-091US, March 2026)<br>Generated: 7-6-2026</i></p>
