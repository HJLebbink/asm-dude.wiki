<b>VFPCLASSPH</b> — Test Types of Packed FP16 Values
<table>
	<tr>
		<td><b>Opcode/ Instruction</b></td>
		<td><b>Op/ En</b></td>
		<td><b>64/32 Bit Mode Support</b></td>
		<td><b>CPUID Feature Flag</b></td>
		<td><b>Description</b></td>
	</tr>
	<tr>
		<td>EVEX.128.NP.0F3A.W0 66 /r /ib VFPCLASSPH k1{k2}, xmm1/m128/m16bcst, imm8</td>
		<td>A</td>
		<td>V/V</td>
		<td>(AVX512_FP16 AND AVX512VL) OR AVX10.1</td>
		<td>Test the input for the following categories: NaN, +0, -0, +Infinity, -Infinity, denormal, finite negative. The immediate field provides a mask bit for each of these category tests. The masked test results are OR-ed together to form a mask result.</td>
	</tr>
	<tr>
		<td>EVEX.256.NP.0F3A.W0 66 /r /ib VFPCLASSPH k1{k2}, ymm1/m256/m16bcst, imm8</td>
		<td>A</td>
		<td>V/V</td>
		<td>(AVX512_FP16 AND AVX512VL) OR AVX10.1</td>
		<td>Test the input for the following categories: NaN, +0, -0, +Infinity, -Infinity, denormal, finite negative. The immediate field provides a mask bit for each of these category tests. The masked test results are OR-ed together to form a mask result.</td>
	</tr>
	<tr>
		<td>EVEX.512.NP.0F3A.W0 66 /r /ib VFPCLASSPH k1{k2}, zmm1/m512/m16bcst, imm8</td>
		<td>A</td>
		<td>V/V</td>
		<td>AVX512_FP16 OR AVX10.1</td>
		<td>Test the input for the following categories: NaN, +0, -0, +Infinity, -Infinity, denormal, finite negative. The immediate field provides a mask bit for each of these category tests. The masked test results are OR-ed together to form a mask result.</td>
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

This instruction checks the packed FP16 values in the source operand for special categories, specified by the set
bits in the imm8 byte. Each set bit in imm8 specifies a category of floating-point values that the input data element
is classified against; see Table 5-12 for the categories. The classified results of all specified categories of an input
value are ORed together to form the final boolean result for the input element. The result is written to the corresponding bits in the destination mask register according to the writemask.

Table 5-12.  Classifier Operations for VFPCLASSPH/VFPCLASSSH
<table>
	<tr>
		<td><b>Bits</b></td>
		<td><b>Category</b></td>
		<td><b>Classifier</b></td>
	</tr>
	<tr>
		<td>imm8[0]</td>
		<td>QNAN</td>
		<td>Checks for QNAN</td>
	</tr>
	<tr>
		<td>imm8[1]</td>
		<td>PosZero</td>
		<td>Checks +0</td>
	</tr>
	<tr>
		<td>imm8[2]</td>
		<td>NegZero</td>
		<td>Checks for -0</td>
	</tr>
	<tr>
		<td>imm8[3]</td>
		<td>PosINF</td>
		<td>Checks for +∞</td>
	</tr>
	<tr>
		<td>imm8[4]</td>
		<td>NegINF</td>
		<td>Checks for −∞</td>
	</tr>
	<tr>
		<td>imm8[5]</td>
		<td>Denormal</td>
		<td>Checks for Denormal</td>
	</tr>
	<tr>
		<td>imm8[6]</td>
		<td>Negative</td>
		<td>Checks for Negative finite</td>
	</tr>
	<tr>
		<td>imm8[7]</td>
		<td>SNAN</td>
		<td>Checks for SNAN</td>
	</tr>
</table>


### Operation

```java
def check_fp_class_fp16(tsrc, imm8):
    negative ← tsrc[15]
    exponent_all_ones ← (tsrc[14:10] == 0x1F)
    exponent_all_zeros ← (tsrc[14:10] == 0)
    mantissa_all_zeros ← (tsrc[9:0] == 0)
    zero ← exponent_all_zeros and mantissa_all_zeros
    signaling_bit ← tsrc[9]
    snan ← exponent_all_ones and not(mantissa_all_zeros) and not(signaling_bit)
    qnan ← exponent_all_ones and not(mantissa_all_zeros) and signaling_bit
    positive_zero ← not(negative) and zero
    negative_zero ← negative and zero
    positive_infinity ← not(negative) and exponent_all_ones and mantissa_all_zeros
    negative_infinity ← negative and exponent_all_ones and mantissa_all_zeros
    denormal ← exponent_all_zeros and not(mantissa_all_zeros)
    finite_negative ← negative and not(exponent_all_ones) and not(zero)
    return (imm8[0] and qnan) OR
        (imm8[1] and positive_zero) OR
        (imm8[2] and negative_zero) OR
        (imm8[3] and positive_infinity) OR
        (imm8[4] and negative_infinity) OR
        (imm8[5] and denormal) OR
        (imm8[6] and finite_negative) OR
        (imm8[7] and snan)
```
#### VFPCLASSPH dest{k2}, src, imm8

```java
VL = 128, 256 or 512
KL ← VL/16
FOR i ← 0 to KL-1:
    IF k2[i] or *no writemask*:
        IF SRC is memory and (EVEX.b = 1):
            tsrc ← SRC.fp16[0]
        ELSE:
            tsrc ← SRC.fp16[i]
        DEST.bit[i] ← check_fp_class_fp16(tsrc, imm8)
    ELSE:
        DEST.bit[i] ← 0
```
### Intel C/C++ Compiler Intrinsic Equivalent
```c
VFPCLASSPH __mmask8 _mm_fpclass_ph_mask (__m128h a, int imm8);
VFPCLASSPH __mmask8 _mm_mask_fpclass_ph_mask (__mmask8 k1, __m128h a, int imm8);
VFPCLASSPH __mmask16 _mm256_fpclass_ph_mask (__m256h a, int imm8);
VFPCLASSPH __mmask16 _mm256_mask_fpclass_ph_mask (__mmask16 k1, __m256h a, int imm8);
VFPCLASSPH __mmask32 _mm512_fpclass_ph_mask (__m512h a, int imm8);
VFPCLASSPH __mmask32 _mm512_mask_fpclass_ph_mask (__mmask32 k1, __m512h a, int imm8);
```
### SIMD Floating-Point Exceptions

None.

 --- 
<p align="right"><i>Source: Intel® 64 and IA-32 Architectures Software Developer's Manual, Combined Volumes (Order Number 325462-091US, March 2026)<br>Generated: 7-6-2026</i></p>
