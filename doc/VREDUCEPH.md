<b>VREDUCEPH</b> — Perform Reduction Transformation on Packed FP16 Values
<table>
	<tr>
		<td><b>Opcode/ Instruction</b></td>
		<td><b>Op/ En</b></td>
		<td><b>64/32 bit Mode Support</b></td>
		<td><b>CPUID Feature Flag</b></td>
		<td><b>Description</b></td>
	</tr>
	<tr>
		<td>EVEX.128.NP.0F3A.W0 56 /r /ib VREDUCEPH xmm1{k1}{z}, xmm2/m128/m16bcst, imm8</td>
		<td>A</td>
		<td>V/V</td>
		<td>(AVX512_FP16 AND AVX512VL) OR AVX10.1</td>
		<td>Perform reduction transformation on packed FP16 values in xmm2/m128/m16bcst by subtracting a number of fraction bits specified by the imm8 field. Store the result in xmm1 subject to writemask k1.</td>
	</tr>
	<tr>
		<td>EVEX.256.NP.0F3A.W0 56 /r /ib VREDUCEPH ymm1{k1}{z}, ymm2/m256/m16bcst, imm8</td>
		<td>A</td>
		<td>V/V</td>
		<td>(AVX512_FP16 AND AVX512VL) OR AVX10.1</td>
		<td>Perform reduction transformation on packed FP16 values in ymm2/m256/m16bcst by subtracting a number of fraction bits specified by the imm8 field. Store the result in ymm1 subject to writemask k1.</td>
	</tr>
	<tr>
		<td>EVEX.512.NP.0F3A.W0 56 /r /ib VREDUCEPH zmm1{k1}{z}, zmm2/m512/m16bcst {sae}, imm8</td>
		<td>A</td>
		<td>V/V</td>
		<td>AVX512_FP16 OR AVX10.1</td>
		<td>Perform reduction transformation on packed FP16 values in zmm2/m512/m16bcst by subtracting a number of fraction bits specified by the imm8 field. Store the result in zmm1 subject to writemask k1.</td>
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
		<td>imm8 (r)</td>
		<td>N/A</td>
	</tr>
</table>


### Description

This instruction performs a reduction transformation of the packed binary encoded FP16 values in the source
operand (the second operand) and store the reduced results in binary FP format to the destination operand (the
first operand) under the writemask k1.

The reduction transformation subtracts the integer part and the leading M fractional bits from the binary FP source
value, where M is a unsigned integer specified by imm8[7:4]. Specifically, the reduction transformation can be
expressed as:
M
−M
dest = src − (ROUND(2 \* src)) \* 2
M
where ROUND() treats src, 2 , and their product as binary FP numbers with normalized significand and biased
exponents.
p
The magnitude of the reduced result can be expressed by considering src = 2 \* man2, where ‘man2’ is the normal-ized significand and ‘p’ is the unbiased exponent.
−M−1
.
Then if RC=RNE: 0 ≤ |ReducedResult| ≤ 2
−M
Then if RC ≠ RNE: 0 ≤ |ReducedResult| < 2
.

This instruction might end up with a precision exception set. However, in case of SPE set (i.e., Suppress Precision
Exception, which is imm8[3]=1), no precision exception is reported.

This instruction may generate tiny non-zero result. If it does so, it does not report underflow exception, even if
underflow exceptions are unmasked (UM flag in MXCSR register is 0).

For special cases, see Table 5-28.
Table 5-28.  VREDUCEPH/VREDUCESH Special Cases
<table>
	<tr>
		<td><b>Input value −M−1</b></td>
		<td><b>Round Mode</b></td>
		<td><b>Returned Value</b></td>
	</tr>
	<tr>
		<td>−M−1 |Src1| < 2</td>
		<td>RNE</td>
		<td>Src1 −M 1</td>
	</tr>
	<tr>
		<td rowspan=4>−M |Src1| < 2</td>
		<td>RU, Src1 > 0Round(Src1 − 2 )</td>
		<td>−M 1</td>
	</tr>
	<tr>
		<td>RU, Src1 ≤ 0Src1</td>
		<td></td>
	</tr>
	<tr>
		<td>RD, Src1 ≥ 0Src1</td>
		<td>−M</td>
	</tr>
	<tr>
		<td>RD, Src1 < 0Round(Src1 + 2 )</td>
		<td>−M</td>
	</tr>
	<tr>
		<td rowspan=2>Src1 = ±0 or Dest = ±0 (Src1 ≠ ∞)</td>
		<td>NOT RD</td>
		<td>+0.0</td>
	</tr>
	<tr>
		<td>RD</td>
		<td>−0.0</td>
	</tr>
	<tr>
		<td>Src1 = ±∞</td>
		<td>Any</td>
		<td>+0.0</td>
	</tr>
	<tr>
		<td>Src1 = ±NAN</td>
		<td>Any</td>
		<td>QNaN (Src1)</td>
	</tr>
</table>

NOTES:
1. The Round(.) function uses rounding controls specified by (imm8[2]? MXCSR.RC: imm8[1:0]).

### Operation

```java
def reduce_fp16(src, imm8):
    nan ← (src.exp = 0x1F) and (src.fraction != 0)
    if nan:
        return QNAN(src)
    m ← imm8[7:4]
    rc ← imm8[1:0]
    rc_source ← imm8[2]
    spe ← imm[3] // suppress precision exception
    tmp ← 2^(-m) * ROUND(2^m * src, spe, rc_source, rc)
    tmp ← src - tmp // using same RC, SPE controls
    return tmp
```
#### VREDUCEPH dest{k1}, src, imm8

```java
VL = 128, 256 or 512
KL ← VL/16
FOR i ← 0 to KL-1:
    IF k1[i] or *no writemask*:
        IF SRC is memory and (EVEX.b = 1):
            tsrc ← src.fp16[0]
        ELSE:
            tsrc ← src.fp16[i]
        DEST.fp16[i] ← reduce_fp16(tsrc, imm8)
    ELSE IF *zeroing*:
        DEST.fp16[i] ← 0
    //else DEST.fp16[i] remains unchanged
```

### Intel C/C++ Compiler Intrinsic Equivalent
```c
VREDUCEPH __m128h _mm_mask_reduce_ph (__m128h src, __mmask8 k, __m128h a, int imm8);
VREDUCEPH __m128h _mm_maskz_reduce_ph (__mmask8 k, __m128h a, int imm8);
VREDUCEPH __m128h _mm_reduce_ph (__m128h a, int imm8);
VREDUCEPH __m256h _mm256_mask_reduce_ph (__m256h src, __mmask16 k, __m256h a, int imm8);
VREDUCEPH __m256h _mm256_maskz_reduce_ph (__mmask16 k, __m256h a, int imm8);
VREDUCEPH __m256h _mm256_reduce_ph (__m256h a, int imm8);
VREDUCEPH __m512h _mm512_mask_reduce_ph (__m512h src, __mmask32 k, __m512h a, int imm8);
VREDUCEPH __m512h _mm512_maskz_reduce_ph (__mmask32 k, __m512h a, int imm8);
VREDUCEPH __m512h _mm512_reduce_ph (__m512h a, int imm8);
VREDUCEPH __m512h _mm512_mask_reduce_round_ph (__m512h src, __mmask32 k, __m512h a, int imm8, const int sae);
VREDUCEPH __m512h _mm512_maskz_reduce_round_ph (__mmask32 k, __m512h a, int imm8, const int sae);
VREDUCEPH __m512h _mm512_reduce_round_ph (__m512h a, int imm8, const int sae);
```
### SIMD Floating-Point Exceptions

Invalid, Precision.

If SPE is enabled, precision exception is not reported (regardless of MXCSR exception mask).

### Other Exceptions

 --- 
<p align="right"><i>Source: Intel® 64 and IA-32 Architectures Software Developer's Manual, Combined Volumes (Order Number 325462-091US, March 2026)<br>Generated: 7-6-2026</i></p>
