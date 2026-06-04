<b>VGETMANTPH</b> — Extract FP16 Vector of Normalized Mantissas from FP16 Vector
<table>
	<tr>
		<td><b>Opcode/ Instruction</b></td>
		<td><b>Op/ En</b></td>
		<td><b>64/32 Bit Mode Support</b></td>
		<td><b>CPUID Feature Flag</b></td>
		<td><b>Description</b></td>
	</tr>
	<tr>
		<td>EVEX.128.NP.0F3A.W0 26 /r /ib VGETMANTPH xmm1{k1}{z}, xmm2/m128/m16bcst, imm8</td>
		<td>A</td>
		<td>V/V</td>
		<td>(AVX512_FP16 AND AVX512VL) OR AVX10.1</td>
		<td>Get normalized mantissa from FP16 vector xmm2/m128/m16bcst and store the result in xmm1, using imm8 for sign control and mantissa interval normalization, subject to writemask k1.</td>
	</tr>
	<tr>
		<td>EVEX.256.NP.0F3A.W0 26 /r /ib VGETMANTPH ymm1{k1}{z}, ymm2/m256/m16bcst, imm8</td>
		<td>A</td>
		<td>V/V</td>
		<td>(AVX512_FP16 AND AVX512VL) OR AVX10.1</td>
		<td>Get normalized mantissa from FP16 vector ymm2/m256/m16bcst and store the result in ymm1, using imm8 for sign control and mantissa interval normalization, subject to writemask k1.</td>
	</tr>
	<tr>
		<td>EVEX.512.NP.0F3A.W0 26 /r /ib VGETMANTPH zmm1{k1}{z}, zmm2/m512/m16bcst {sae}, imm8</td>
		<td>A</td>
		<td>V/V</td>
		<td>AVX512_FP16 OR AVX10.1</td>
		<td>Get normalized mantissa from FP16 vector zmm2/m512/m16bcst and store the result in zmm1, using imm8 for sign control and mantissa interval normalization, subject to writemask k1.</td>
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

This instruction converts the FP16 values in the source operand (the second operand) to FP16 values with the
mantissa normalization and sign control specified by the imm8 byte, see Table 5-17. The converted results are
written to the destination operand (the first operand) using writemask k1. The normalized mantissa is specified by
interv (imm8[1:0]) and the sign control (SC) is specified by bits 3:2 of the immediate byte.

The destination elements are updated according to the writemask.

Table 5-17.  imm8 Controls for VGETMANTPH/VGETMANTSH
<table>
	<tr>
		<td><b>imm8 Bits</b></td>
		<td><b>Definition</b></td>
	</tr>
	<tr>
		<td>imm8[7:4]</td>
		<td>Must be zero.</td>
	</tr>
	<tr>
		<td>imm8[3:2]</td>
		<td>Sign Control (SC) 0b00: Sign(SRC) 0b01: 0 0b1x: QNaN_Indefinite if sign(SRC)!=0</td>
	</tr>
	<tr>
		<td>imm8[1:0]</td>
		<td>Interv 0b00: Interval is [1, 2) 0b01: Interval is [1/2, 2) 0b10: Interval is [1/2, 1) 0b11: Interval is [3/4, 3/2)</td>
	</tr>
</table>

For each input FP16 value x, The conversion operation is:

k
GetMant(x) = ±2 |x.significand|
where:
1 ≤ |x.significand| < 2
Unbiased exponent k depends on the interval range defined by interv and whether the exponent of the source is
even or odd. The sign of the final result is determined by the sign control and the source sign and the leading frac-tion bit.

The encoded value of imm8[1:0] and sign control are shown in Table 5-17.

Each converted FP16 result is encoded according to the sign control, the unbiased exponent k (adding bias) and a
mantissa normalized to the range specified by interv.

The GetMant() function follows Table 5-18 when dealing with floating-point special numbers.

Table 5-18.  GetMant() Special Float Values Behavior
<table>
	<tr>
		<td><b>Input</b></td>
		<td><b>Result</b></td>
		<td><b>Exceptions / Comments</b></td>
	</tr>
	<tr>
		<td>NaN</td>
		<td>QNaN(SRC)</td>
		<td>Ignore interv. If (SRC = SNaN), then #IE.</td>
	</tr>
	<tr>
		<td>+∞</td>
		<td>1.0</td>
		<td>Ignore interv.</td>
	</tr>
	<tr>
		<td>+0</td>
		<td>1.0 Ignore interv.</td>
		<td></td>
	</tr>
	<tr>
		<td>-0</td>
		<td>IF (SC[0]) THEN +1.0 ELSE -1.0</td>
		<td>Ignore interv.</td>
	</tr>
	<tr>
		<td>-∞</td>
		<td>IF (SC[1]) THEN {QNaN_Indefinite} ELSE { IF (SC[0]) THEN +1.0 ELSE -1.0<sup>1</sup></td>
		<td>Ignore interv. If (SC[1]), then #IE.</td>
	</tr>
	<tr>
		<td>negative</td>
		<td>SC[1] ? QNaN_Indefinite : Getmant(SRC)<sup>1</sup></td>
		<td>If (SC[1]), then #IE.</td>
	</tr>
</table>

NOTES:
1. In case SC[1]==0, the sign of Getmant(SRC) is declared according to SC[0].

### Operation

```java
def getmant_fp16(src, sign_control, normalization_interval):
    bias ← 15
    dst.sign ← sign_control[0] ? 0 : src.sign
    signed_one ← sign_control[0] ? +1.0 : -1.0
    dst.exp ← src.exp
    dst.fraction ← src.fraction
    zero ← (dst.exp = 0) and (dst.fraction = 0)
    denormal ← (dst.exp = 0) and (dst.fraction != 0)
    infinity ← (dst.exp = 0x1F) and (dst.fraction = 0)
    nan ← (dst.exp = 0x1F) and (dst.fraction != 0)
    src_signaling ← src.fraction[9]
    snan ← nan and (src_signaling = 0)
    positive ← (src.sign = 0)
    negative ← (src.sign = 1)
    if nan:
        if snan:
            MXCSR.IE ← 1
        return qnan(src)
    if positive and (zero or infinity):
        return 1.0
    if negative:
        if zero:
            return signed_one
        if infinity:
```
```java
            if sign_control[1]:
                MXCSR.IE ← 1
                return QNaN_Indefinite
            return signed_one
        if sign_control[1]:
            MXCSR.IE ← 1
            return QNaN_Indefinite
    if denormal:
        jbit ← 0
        dst.exp ← bias
                            // set exponent to bias value
        while jbit = 0:
            jbit ← dst.fraction[9]
            dst.fraction ← dst.fraction << 1
            dst.exp : = dst.exp - 1
        MXCSR.DE ← 1
    unbaiased_exp ← dst.exp - bias
    odd_exp ← unbaiased_exp[0]
    signaling_bit ← dst.fraction[9]
    if normalization_interval = 0b00:
        dst.exp ← bias
    else if normalization_interval = 0b01:
        dst.exp ← odd_exp ? bias-1 : bias
    else if normalization_interval = 0b10:
        dst.exp ← bias-1
    else if normalization_interval = 0b11:
        dst.exp ← signaling_bit ? bias-1 : bias
    return dst
```
#### VGETMANTPH dest{k1}, src, imm8

```java
VL = 128, 256 or 512
KL ← VL/16
sign_control ← imm8[3:2]
normalization_interval ← imm8[1:0]
FOR i ← 0 to KL-1:
    IF k1[i] or *no writemask*:
        IF SRC is memory and (EVEX.b = 1):
            tsrc ← src.fp16[0]
        ELSE:
            tsrc ← src.fp16[i]
        DEST.fp16[i] ← getmant_fp16(tsrc, sign_control, normalization_interval)
    ELSE IF *zeroing*:
        DEST.fp16[i] ← 0
    //else DEST.fp16[i] remains unchanged
```

### Intel C/C++ Compiler Intrinsic Equivalent
```c
VGETMANTPH __m128h _mm_getmant_ph (__m128h a, _MM_MANTISSA_NORM_ENUM norm, _MM_MANTISSA_SIGN_ENUM sign);
VGETMANTPH __m128h _mm_mask_getmant_ph (__m128h src, __mmask8 k, __m128h a, _MM_MANTISSA_NORM_ENUM norm,
_MM_MANTISSA_SIGN_ENUM sign);
VGETMANTPH __m128h _mm_maskz_getmant_ph (__mmask8 k, __m128h a, _MM_MANTISSA_NORM_ENUM norm,
_MM_MANTISSA_SIGN_ENUM sign);
VGETMANTPH __m256h _mm256_getmant_ph (__m256h a, _MM_MANTISSA_NORM_ENUM norm, _MM_MANTISSA_SIGN_ENUM sign);
VGETMANTPH __m256h _mm256_mask_getmant_ph (__m256h src, __mmask16 k, __m256h a, _MM_MANTISSA_NORM_ENUM norm,
_MM_MANTISSA_SIGN_ENUM sign);
VGETMANTPH __m256h _mm256_maskz_getmant_ph (__mmask16 k, __m256h a, _MM_MANTISSA_NORM_ENUM norm,
_MM_MANTISSA_SIGN_ENUM sign);
VGETMANTPH __m512h _mm512_getmant_ph (__m512h a, _MM_MANTISSA_NORM_ENUM norm, _MM_MANTISSA_SIGN_ENUM sign);
VGETMANTPH __m512h _mm512_mask_getmant_ph (__m512h src, __mmask32 k, __m512h a, _MM_MANTISSA_NORM_ENUM norm,
_MM_MANTISSA_SIGN_ENUM sign);
VGETMANTPH __m512h _mm512_maskz_getmant_ph (__mmask32 k, __m512h a, _MM_MANTISSA_NORM_ENUM norm,
_MM_MANTISSA_SIGN_ENUM sign);
VGETMANTPH __m512h _mm512_getmant_round_ph (__m512h a, _MM_MANTISSA_NORM_ENUM norm,
_MM_MANTISSA_SIGN_ENUM sign, const int sae);
VGETMANTPH __m512h _mm512_mask_getmant_round_ph (__m512h src, __mmask32 k, __m512h a, _MM_MANTISSA_NORM_ENUM
norm, _MM_MANTISSA_SIGN_ENUM sign, const int sae);
VGETMANTPH __m512h _mm512_maskz_getmant_round_ph (__mmask32 k, __m512h a, _MM_MANTISSA_NORM_ENUM norm,
_MM_MANTISSA_SIGN_ENUM sign, const int sae);
```
### SIMD Floating-Point Exceptions

Invalid, Denormal.

### Other Exceptions

 --- 
<p align="right"><i>Source: Intel® 64 and IA-32 Architectures Software Developer's Manual, Combined Volumes (Order Number 325462-091US, March 2026)<br>Generated: 7-6-2026</i></p>
