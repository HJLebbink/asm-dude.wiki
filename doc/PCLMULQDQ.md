<b>PCLMULQDQ</b> — Carry-Less Multiplication Quadword
<table>
	<tr>
		<td><b>Opcode/ Instruction</b></td>
		<td><b>Op/ En</b></td>
		<td><b>64/32 bit Mode Support</b></td>
		<td><b>CPUID Feature Flag</b></td>
		<td><b>Description</b></td>
	</tr>
	<tr>
		<td>66 0F 3A 44 /r ib PCLMULQDQ xmm1, xmm2/m128, imm8</td>
		<td>A</td>
		<td>V/V</td>
		<td>PCLMULQDQ</td>
		<td>Performs carry-less multiplication of one quadword of xmm1 by one quadword of xmm2/m128, stores the 128-bit result in xmm1. The immediate is used to determine which quadwords of xmm1 and xmm2/m128 should be used.</td>
	</tr>
	<tr>
		<td>VEX.128.66.0F3A.WIG 44 /r ib VPCLMULQDQ xmm1, xmm2, xmm3/m128, imm8</td>
		<td>BV/V</td>
		<td></td>
		<td>PCLMULQDQ AVX</td>
		<td>Performs carry-less multiplication of one quadword of xmm2 by one quadword of xmm3/m128, stores the 128-bit result in xmm1. The immediate is used to determine which quadwords of xmm2 and xmm3/m128 should be used.</td>
	</tr>
	<tr>
		<td>VEX.256.66.0F3A.WIG 44 /r /ib VPCLMULQDQ ymm1, ymm2, ymm3/m256, imm8</td>
		<td>BV/V</td>
		<td></td>
		<td>VPCLMULQDQ AVX</td>
		<td>For each 128-bit lane, performs two carry-less multiplications of one quadword of ymm2 by one quadword of ymm3/m256, stores the two 128-bit results in ymm1. The immediate is used to determine which quadword in each 128-bit lane of ymm2 and ymm3/m256 should be used.</td>
	</tr>
	<tr>
		<td>EVEX.128.66.0F3A.WIG 44 /r /ib VPCLMULQDQ xmm1, xmm2, xmm3/m128, imm8</td>
		<td>CV/V</td>
		<td></td>
		<td>VPCLMULQDQ (AVX512VL OR AVX10.1)</td>
		<td>Performs carry-less multiplication of one quadword of xmm2 by one quadword of xmm3/m128, stores the 128-bit result in xmm1. The immediate is used to determine which quadwords of xmm2 and xmm3/m128 should be used.</td>
	</tr>
	<tr>
		<td>EVEX.256.66.0F3A.WIG 44 /r /ib VPCLMULQDQ ymm1, ymm2, ymm3/m256, imm8</td>
		<td>CV/V</td>
		<td></td>
		<td>VPCLMULQDQ (AVX512VL OR AVX10.1)</td>
		<td>For each 128-bit lane, performs two carry-less multiplications of one quadword of ymm2 by one quadword of ymm3/m256, stores the two 128-bit results in ymm1. The immediate is used to determine which quadword in each 128-bit lane of ymm2 and ymm3/m256 should be used.</td>
	</tr>
	<tr>
		<td>EVEX.512.66.0F3A.WIG 44 /r /ib VPCLMULQDQ zmm1, zmm2, zmm3/m512, imm8</td>
		<td>CV/V</td>
		<td></td>
		<td>VPCLMULQDQ (AVX512F OR AVX10.1)</td>
		<td>For each 128-bit lane, performs two carry-less multiplications of one quadword of zmm2 by one quadword of zmm3/m512, stores the four 128-bit results in zmm1. The immediate is used to determine which quadword in each 128-bit lane of zmm2 and zmm3/m512 should be used.</td>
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
		<td>N/A</td>
		<td>ModRM:reg (r, w)</td>
		<td>ModRM:r/m (r)</td>
		<td>imm8</td>
		<td>N/A</td>
	</tr>
	<tr>
		<td>B</td>
		<td>N/A</td>
		<td>ModRM:reg (w)</td>
		<td>VEX.vvvv (r)</td>
		<td>ModRM:r/m (r)</td>
		<td>imm8</td>
	</tr>
	<tr>
		<td>C</td>
		<td>Full Mem</td>
		<td>ModRM:reg (w)</td>
		<td>EVEX.vvvv (r)</td>
		<td>ModRM:r/m (r)</td>
		<td>imm8 (r)</td>
	</tr>
</table>


### Description

Performs packed carry-less multiplication of quadword pairs. XMM versions perform a single multiply of a pair of
quadwords. YMM versions perform two packed multiplies of pairs of quadwords. ZMM versions perform four packed
multiplies of pairs of quadwords. Bits 4 and 0 are used to select which 64-bit half of each operand to use according
to Table 4-14, other bits of the immediate byte are ignored.

The EVEX encoded form of this instruction does not support memory fault suppression.

Table 4-14. PCLMULQDQ Quadword Selection of Immediate Byte
<table>
	<tr>
		<td><b>Imm[4]</b></td>
		<td><b>Imm[0]</b></td>
		<td><b>PCLMULQDQ Operation<sup>1</sup></b></td>
	</tr>
	<tr>
		<td>00CL_MUL( SRC2 [63:0], SRC1[63:0] )</td>
		<td></td>
		<td>1</td>
	</tr>
	<tr>
		<td>0</td>
		<td>1</td>
		<td>CL_MUL( SRC2[63:0], SRC1[127:64] )</td>
	</tr>
	<tr>
		<td>1</td>
		<td>0</td>
		<td>CL_MUL( SRC2[127:64], SRC1[63:0] )</td>
	</tr>
	<tr>
		<td>1</td>
		<td>1</td>
		<td>CL_MUL( SRC2[127:64], SRC1[127:64] )</td>
	</tr>
</table>

NOTES:
1. SRC2 denotes the second source operand, which can be a register or memory; SRC1 denotes the first source and destination operand.

The first source operand and the destination operand are the same and must be a ZMM/YMM/XMM register. The
second source operand can be a ZMM/YMM/XMM register or a 512/256/128-bit memory location. Bits (VL_MAX-1:128) of the corresponding YMM destination register remain unchanged.

Compilers and assemblers may implement the following pseudo-op syntax to simplify programming and emit the
required encoding for imm8.

Table 4-15.  Pseudo-Op and PCLMULQDQ Implementation
<table>
	<tr>
		<td><b>Pseudo-Op</b></td>
		<td><b>Imm8 Encoding</b></td>
	</tr>
	<tr>
		<td>PCLMULLQLQDQ xmm1, xmm2</td>
		<td>0000_0000B</td>
	</tr>
	<tr>
		<td>PCLMULHQLQDQ xmm1, xmm2</td>
		<td>0000_0001B</td>
	</tr>
	<tr>
		<td>PCLMULLQHQDQ xmm1, xmm2</td>
		<td>0001_0000B</td>
	</tr>
	<tr>
		<td>PCLMULHQHQDQ xmm1, xmm2</td>
		<td>0001_0001B</td>
	</tr>
</table>


### Operation

```java
define PCLMUL128(X,Y):
                            // helper function
    FOR i ← 0 to 63:
        TMP [ i ] ← X[ 0 ] and Y[ i ]
        FOR j ← 1 to i:
            TMP [ i ] ← TMP [ i ] xor (X[ j ] and Y[ i - j ])
        DEST[ i ] ← TMP[ i ]
    FOR i ← 64 to 126:
        TMP [ i ] ← 0
        FOR j ← i - 63 to 63:
            TMP [ i ] ← TMP [ i ] xor (X[ j ] and Y[ i - j ])
        DEST[ i ] ← TMP[ i ]
    DEST[127] ← 0;
    RETURN DEST
                            // 128b vector
```

#### PCLMULQDQ (SSE Version)

```java
IF imm8[0] = 0:
    TEMP1 ← SRC1.qword[0]
ELSE:
    TEMP1 ← SRC1.qword[1]
IF imm8[4] = 0:
    TEMP2 ← SRC2.qword[0]
ELSE:
    TEMP2 ← SRC2.qword[1]
DEST[127:0] ← PCLMUL128(TEMP1, TEMP2)
```
#### VPCLMULQDQ (128b and 256b VEX Encoded Versions)

```java
(KL,VL) = (1,128), (2,256)
FOR i= 0 to KL-1:
    IF imm8[0] = 0:
        TEMP1 ← SRC1.xmm[i].qword[0]
    ELSE:
        TEMP1 ← SRC1.xmm[i].qword[1]
    IF imm8[4] = 0:
        TEMP2 ← SRC2.xmm[i].qword[0]
    ELSE:
        TEMP2 ← SRC2.xmm[i].qword[1]
    DEST.xmm[i] ← PCLMUL128(TEMP1, TEMP2)
```
#### VPCLMULQDQ (EVEX Encoded Version)

```java
(KL,VL) = (1,128), (2,256), (4,512)
FOR i = 0 to KL-1:
    IF imm8[0] = 0:
        TEMP1 ← SRC1.xmm[i].qword[0]
    ELSE:
        TEMP1 ← SRC1.xmm[i].qword[1]
    IF imm8[4] = 0:
        TEMP2 ← SRC2.xmm[i].qword[0]
    ELSE:
        TEMP2 ← SRC2.xmm[i].qword[1]
    DEST.xmm[i] ← PCLMUL128(TEMP1, TEMP2)
```
### Intel C/C++ Compiler Intrinsic Equivalent
```c
(V)PCLMULQDQ __m128i  _mm_clmulepi64_si128 (__m128i, __m128i, const int)
VPCLMULQDQ __m256i _mm256_clmulepi64_epi128(__m256i, __m256i, const int);
VPCLMULQDQ __m512i _mm512_clmulepi64_epi128(__m512i, __m512i, const int);
```
### SIMD Floating-Point Exceptions

None.

### Other Exceptions

See Table 2-21, “Type 4 Class Exception Conditions,” additionally:
<p>#UD
If VEX.L = 1.

 --- 
<p align="right"><i>Source: Intel® 64 and IA-32 Architectures Software Developer's Manual, Combined Volumes (Order Number 325462-091US, March 2026)<br>Generated: 7-6-2026</i></p>
