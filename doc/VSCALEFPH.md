<b>VSCALEFPH</b> — Scale Packed FP16 Values with FP16 Values
<table>
	<tr>
		<td><b>Opcode/ Instruction</b></td>
		<td><b>Op/ En</b></td>
		<td><b>64/32 bit Mode Support</b></td>
		<td><b>CPUID Feature Flag</b></td>
		<td><b>Description</b></td>
	</tr>
	<tr>
		<td>EVEX.128.66.MAP6.W0 2C /r VSCALEFPH xmm1{k1}{z}, xmm2, xmm3/m128/m16bcst</td>
		<td>A</td>
		<td>V/V</td>
		<td>(AVX512_FP16 AND AVX512VL) OR AVX10.1</td>
		<td>Scale the packed FP16 values in xmm2 using values from xmm3/m128/m16bcst, and store the result in xmm1 subject to writemask k1.</td>
	</tr>
	<tr>
		<td>EVEX.256.66.MAP6.W0 2C /r VSCALEFPH ymm1{k1}{z}, ymm2, ymm3/m256/m16bcst</td>
		<td>A</td>
		<td>V/V</td>
		<td>(AVX512_FP16 AND AVX512VL) OR AVX10.1</td>
		<td>Scale the packed FP16 values in ymm2 using values from ymm3/m256/m16bcst, and store the result in ymm1 subject to writemask k1.</td>
	</tr>
	<tr>
		<td>EVEX.512.66.MAP6.W0 2C /r VSCALEFPH zmm1{k1}{z}, zmm2, zmm3/m512/m16bcst {er}</td>
		<td>A</td>
		<td>V/V</td>
		<td>AVX512_FP16 OR AVX10.1</td>
		<td>Scale the packed FP16 values in zmm2 using values from zmm3/m512/m16bcst, and store the result in zmm1 subject to writemask k1.</td>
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
		<td>VEX.vvvv (r)</td>
		<td>ModRM:r/m (r)</td>
		<td>N/A</td>
	</tr>
</table>


### Description

This instruction performs a floating-point scale of the packed FP16 values in the first source operand by multiplying
it by 2 to the power of the FP16 values in second source operand. The destination elements are updated according
to the writemask.

The equation of this operation is given by:
floor(zmm3)
.
zmm1 := zmm2 \* 2
Floor(zmm3) means maximum integer value ≤ zmm3.

If the result cannot be represented in FP16, then the proper overflow response (for positive scaling operand), or
the proper underflow response (for negative scaling operand), is issued. The overflow and underflow responses are
dependent on the rounding mode (for IEEE-compliant rounding), as well as on other settings in MXCSR (exception
mask bits), and on the SAE bit.

Handling of special-case input values are listed in Table 5-39 and Table 5-40.

Table 5-39.  VSCALEFPH/VSCALEFSH Special Cases
<table>
	<tr>
		<td rowspan=2><b>Src1</b></td>
		<td colspan=4><b>Src2</b></td>
		<td rowspan=2><b>Set IE</b></td>
	</tr>
	<tr>
		<td>±NaN</td>
		<td>+INF</td>
		<td>−INF</td>
		<td>0/Denorm/Norm</td>
	</tr>
	<tr>
		<td>±QNaN</td>
		<td>QNaN(Src1)</td>
		<td>+INF</td>
		<td>+0</td>
		<td>QNaN(Src1)</td>
		<td>IF either source is SNaN</td>
	</tr>
	<tr>
		<td>±SNaN</td>
		<td>QNaN(Src1)</td>
		<td>QNaN(Src1)</td>
		<td>QNaN(Src1)</td>
		<td>QNaN(Src1)</td>
		<td>YES</td>
	</tr>
	<tr>
		<td>±INF</td>
		<td>QNaN(Src2)</td>
		<td>Src1</td>
		<td>QNaN_Indefinite</td>
		<td>Src1</td>
		<td>IF Src2 is SNaN or −INF</td>
	</tr>
	<tr>
		<td>±0</td>
		<td>QNaN(Src2)</td>
		<td>QNaN_Indefinite</td>
		<td>Src1</td>
		<td>Src1</td>
		<td>IF Src2 is SNaN or +INF</td>
	</tr>
	<tr>
		<td>Denorm/Norm</td>
		<td>QNaN(Src2)</td>
		<td>±INF (Src1 sign)</td>
		<td>±0 (Src1 sign)</td>
		<td>Compute Result</td>
		<td>IF Src2 is SNaN</td>
	</tr>
</table>

Table 5-40.  Additional VSCALEFPH/VSCALEFSH Special Cases
<table>
	<tr>
		<td><b>Special Case -24</b></td>
		<td><b>Returned Value</b></td>
		<td><b>Faults</b></td>
	</tr>
	<tr>
		<td>-24 |result| < 2<sup>16</sup></td>
		<td>±0 or ±Min-Denormal (Src1 sign)</td>
		<td>Underflow</td>
	</tr>
	<tr>
		<td>|result| ≥ 2<sup>16</sup></td>
		<td>±INF (Src1 sign) or ±Max-Denormal (Src1 sign)</td>
		<td>Overflow</td>
	</tr>
</table>


### Operation

```java
def scale_fp16(src1,src2):
    tmp1 ← src1
    tmp2 ← src2
    return tmp1 * POW(2, FLOOR(tmp2))
```
#### VSCALEFPH dest{k1}, src1, src2

```java
VL = 128, 256, or 512
KL ← VL / 16
IF (VL = 512) AND (EVEX.b = 1) and no memory operand:
    SET_RM(EVEX.RC)
ELSE
    SET_RM(MXCSR.RC)
FOR i ← 0 to KL-1:
    IF k1[i] or *no writemask*:
        IF SRC2 is memory and (EVEX.b = 1):
            tsrc ← src2.fp16[0]
        ELSE:
            tsrc ← src2.fp16[i]
        dest.fp16[i] ← scale_fp16(src1.fp16[i],tsrc)
    ELSE IF *zeroing*:
        dest.fp16[i] ← 0
    //else dest.fp16[i] remains unchanged
```

### Intel C/C++ Compiler Intrinsic Equivalent
```c
VSCALEFPH __m128h _mm_mask_scalef_ph (__m128h src, __mmask8 k, __m128h a, __m128h b);
VSCALEFPH __m128h _mm_maskz_scalef_ph (__mmask8 k, __m128h a, __m128h b);
VSCALEFPH __m128h _mm_scalef_ph (__m128h a, __m128h b);
VSCALEFPH __m256h _mm256_mask_scalef_ph (__m256h src, __mmask16 k, __m256h a, __m256h b);
VSCALEFPH __m256h _mm256_maskz_scalef_ph (__mmask16 k, __m256h a, __m256h b);
VSCALEFPH __m256h _mm256_scalef_ph (__m256h a, __m256h b);
VSCALEFPH __m512h _mm512_mask_scalef_ph (__m512h src, __mmask32 k, __m512h a, __m512h b);
VSCALEFPH __m512h _mm512_maskz_scalef_ph (__mmask32 k, __m512h a, __m512h b);
VSCALEFPH __m512h _mm512_scalef_ph (__m512h a, __m512h b);
VSCALEFPH __m512h _mm512_mask_scalef_round_ph (__m512h src, __mmask32 k, __m512h a, __m512h b, const int rounding);
VSCALEFPH __m512h _mm512_maskz_scalef_round_ph (__mmask32 k, __m512h a, __m512h b, const int;
VSCALEFPH __m512h _mm512_scalef_round_ph (__m512h a, __m512h b, const int rounding);
```
### SIMD Floating-Point Exceptions

Overflow, Underflow, Invalid, Precision, Denormal (for Src1).

Denormal is not reported for Src2.

### Other Exceptions

 --- 
<p align="right"><i>Source: Intel® 64 and IA-32 Architectures Software Developer's Manual, Combined Volumes (Order Number 325462-091US, March 2026)<br>Generated: 7-6-2026</i></p>
