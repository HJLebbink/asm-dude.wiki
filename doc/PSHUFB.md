<b>PSHUFB</b> — Packed Shuffle Bytes
<table>
	<tr>
		<td><b>Opcode/ Instruction<sup>1</sup></b></td>
		<td><b>Op/ En</b></td>
		<td><b>64/32 bit Mode Support</b></td>
		<td><b>CPUID Feature Flag</b></td>
		<td><b>Description</b></td>
	</tr>
	<tr>
		<td>NP 0F 38 00 /r PSHUFB mm1, mm2/m64<sup>1</sup></td>
		<td>A</td>
		<td>V/V</td>
		<td>SSSE3</td>
		<td>Shuffle bytes in mm1 according to contents of mm2/m64.</td>
	</tr>
	<tr>
		<td>66 0F 38 00 /r PSHUFB xmm1, xmm2/m128</td>
		<td>A</td>
		<td>V/V</td>
		<td>SSSE3</td>
		<td>Shuffle bytes in xmm1 according to contents of xmm2/m128.</td>
	</tr>
	<tr>
		<td>VEX.128.66.0F38.WIG 00 /r VPSHUFB xmm1, xmm2, xmm3/m128</td>
		<td>B</td>
		<td>V/V</td>
		<td>AVX</td>
		<td>Shuffle bytes from xmm2 into xmm1 according to contents of xmm3/m128.</td>
	</tr>
	<tr>
		<td>VEX.256.66.0F38.WIG 00 /r VPSHUFB ymm1, ymm2, ymm3/m256</td>
		<td>B</td>
		<td>V/V</td>
		<td>AVX2</td>
		<td>Shuffle bytes from ymm2 into ymm1 according to contents of ymm3/m256.</td>
	</tr>
	<tr>
		<td>EVEX.128.66.0F38.WIG 00 /r VPSHUFB xmm1 {k1}{z}, xmm2, xmm3/m128</td>
		<td>C</td>
		<td>V/V</td>
		<td>(AVX512VL AND AVX512BW) OR AVX10.1</td>
		<td>Shuffle bytes from xmm2 into xmm1 according to contents of xmm3/m128 under write mask k1.</td>
	</tr>
	<tr>
		<td>EVEX.256.66.0F38.WIG 00 /r VPSHUFB ymm1 {k1}{z}, ymm2, ymm3/m256</td>
		<td>C</td>
		<td>V/V</td>
		<td>(AVX512VL AND AVX512BW) OR AVX10.1</td>
		<td>Shuffle bytes from ymm2 into ymm1 according to contents of ymm3/m256 under write mask k1.</td>
	</tr>
	<tr>
		<td>EVEX.512.66.0F38.WIG 00 /r VPSHUFB zmm1 {k1}{z}, zmm2, zmm3/m512</td>
		<td>CV/V</td>
		<td></td>
		<td>AVX512BW OR AVX10.1</td>
		<td>Shuffle bytes from zmm2 into zmm1 according to contents of zmm3/m512 under write mask k1.</td>
	</tr>
</table>

NOTES:
®
1. See note in Section 2.5, “Intel® AVX and Intel® SSE Instruction Exception Classification,” in the Intel 64 and IA-32 Architectures Software Developer’s Manual, Volume 2A, and Section 25.25.3, “Exception Conditions of Legacy SIMD Instructions Operating on MMX
®
Registers,” in the Intel 64 and IA-32 Architectures Software Developer’s Manual, Volume 3B.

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
		<td>ModRM:reg (r, w)</td>
		<td>ModRM:r/m (r)</td>
		<td>N/A</td>
		<td>N/A</td>
	</tr>
	<tr>
		<td>B</td>
		<td>N/A</td>
		<td>ModRM:reg (w)</td>
		<td>VEX.vvvv (r)</td>
		<td>ModRM:r/m (r)</td>
		<td>N/A</td>
	</tr>
	<tr>
		<td>C</td>
		<td>Full Mem</td>
		<td>ModRM:reg (w)</td>
		<td>EVEX.vvvv (r)</td>
		<td>ModRM:r/m (r)</td>
		<td>N/A</td>
	</tr>
</table>


### Description

PSHUFB (with no VEX or EVEX prefix) performs an in-place shuffle of bytes in the destination operand (the first
operand) according to the shuffle control mask in the source operand (the second operand). The instruction
permutes the data in the destination operand, leaving the shuffle mask unaffected. If the most significant bit
(bit[7]) of each byte of the shuffle control mask is set, then constant zero is written in the result byte. Each byte in
the shuffle control mask forms an index to permute the corresponding byte in the destination operand. The value
of each index is the least significant 3 bits (64-bit operation) or 4 bits (128-bit operation) of the shuffle control
byte. See Figure 4-15 for an example for 64-bit operation.

The 128-bit forms of PSHUFB leave bits MAXVL–1:128 of the destination register unchanged. A 128-bit memory
operand must be aligned on a 16-byte boundary or a general-protection exception (\#GP) will be generated. In 64-bit mode, the REX prefix can be used to access XMM8-XMM15.

The following items apply to VPSHUFB, encoded with a VEX or EVEX prefix:

 * Each of these forms uses shuffle control bytes in its second source operand to select which bytes in the first
source operand to copy to the destination operand.

 * These forms operate in one, two, or four 16-byte “lanes.” As with the 128-bit form of PSHUFB (above), the low
4 bits of each shuffle control byte determines which of 16 bytes in a source lane is copied to the appropriate
byte in the corresponding destination lane.

 * The 128-bit and 256-bit versions of these forms zero upper bits in the destination register beyond the
instruction’s operand size.

 * The EVEX-encoded versions update their destination conditionally with writemask k1.

### Operation


#### PSHUFB (with 64-bit MMX operands)

```java
TEMP ← DEST
FOR destpos ← 0 TO 7
    shufbyte ← SRC.byte[destpos];
    IF shufbyte & 80H = 80H
        THEN DEST.byte[destpos] ← 0;
        ELSE
            srcpos ← shufbyte & 07H;
            DEST.byte[destpos] ← TEMP.byte[srcpos];
    FI;
PSHUFB (with 128-bit SSE operands)
TEMP ← DEST;
FOR destpos ← 0 TO 15
    shufbyte ← SRC.byte[destpos];
    IF shufbyte & 80H = 80H
        THEN DEST.byte[destpos] ← 0;
        ELSE
            srcpos ← shufbyte & 0FH;
            DEST.byte[destpos] ← TEMP.byte[srcpos];
    FI;
```
#### VPSHUFB (VEX.128 encoded version)

```java
FOR destpos ← 0 TO 15
    shufbyte ← SRC2.byte[destpos];
    IF shufbyte & 80H = 80H
        THEN DEST.byte[destpos] ← 0;
        ELSE
            srcpos ← shufbyte & 0FH;
            DEST.byte[destpos] ← SRC1.byte[srcpos];
    FI;
```
#### VPSHUFB (VEX.256 encoded version)

```java
FOR lane ← 0 to 1
    FOR lanepos ← 0 TO 15
        destpos ← 16 * lane + lanepos;
        shufbyte ← SRC2.byte[destpos];
        IF shufbyte & 80H = 80H
            THEN DEST.byte[destpos] ← 0;
            ELSE
                srcpos ← 16 * lane + (shufbyte & 0FH);
                DEST.byte[destpos] ← SRC1.byte[srcpos];
        FI;
```

#### VPSHUFB (EVEX encoded versions)

```java
// VL is 128, 256, or 512, depending on instruction encoding
// no masking if EVEX.aaa = 0; zeroing if EVEX.z = 1
FOR lane ← 0 to VL/128 – 1
    FOR lanepos ← 0 TO 15
        destpos ← 16 * lane + lanepos;
        IF no masking OR k[destpos] = 1
                            // using selected bit from k register
            THEN
                shufbyte ← SRC2.byte[destpos];
                IF shufbyte & 80H = 80H
                    THEN DEST.byte[destpos] ← 0;
                    ELSE
                        srcpos ← 16 * lane + (shufbyte & 0FH);
                        DEST.byte[destpos] ← SRC1.byte[srcpos];
                FI;
            ELSE IF zeroing
                            // if not zeroing, DEST.byte[destpos] is unchanged
                THEN DEST.byte[destpos] ← 0;
        FI;
```
<table>
	<tr>
		<td colspan=11 rowspan=8><b>MM2 07H         07H              FFH               80H               01H           00H               00H            00H MM1 04H         01H              07H               03H               02H           02H               FFH            01H MM1 04H         04H              00H               00H               FFH           01H               01H            01H</b></td>
	</tr>
	<tr>
		<td>07H         07H              FFH               80H               01H           00H               00H            00H</td>
		<td></td>
		<td></td>
		<td></td>
		<td></td>
		<td></td>
		<td></td>
		<td colspan=2></td>
	</tr>
	<tr>
	</tr>
	<tr>
		<td>04H         01H              07H               03H               02H           02H               FFH            01H</td>
		<td></td>
		<td></td>
		<td></td>
		<td></td>
		<td></td>
		<td></td>
		<td colspan=2></td>
	</tr>
	<tr>
	</tr>
	<tr>
		<td>04H         04H              00H               00H               FFH           01H               01H            01H</td>
		<td></td>
		<td></td>
		<td></td>
		<td></td>
		<td></td>
		<td></td>
		<td colspan=2></td>
	</tr>
	<tr>
	</tr>
	<tr>
	</tr>
</table>


#### Figure 4-15.  PSHUFB with 64-Bit Operands

```java
```
### Intel C/C++ Compiler Intrinsic Equivalent
```c
VPSHUFB __m512i _mm512_shuffle_epi8(__m512i a, __m512i b);
VPSHUFB __m512i _mm512_mask_shuffle_epi8(__m512i s, __mmask64 k, __m512i a, __m512i b);
VPSHUFB __m512i _mm512_maskz_shuffle_epi8( __mmask64 k, __m512i a, __m512i b);
VPSHUFB __m256i _mm256_mask_shuffle_epi8(__m256i s, __mmask32 k, __m256i a, __m256i b);
VPSHUFB __m256i _mm256_maskz_shuffle_epi8( __mmask32 k, __m256i a, __m256i b);
VPSHUFB __m128i _mm_mask_shuffle_epi8(__m128i s, __mmask16 k, __m128i a, __m128i b);
VPSHUFB __m128i _mm_maskz_shuffle_epi8( __mmask16 k, __m128i a, __m128i b);
PSHUFB: __m64 _mm_shuffle_pi8 (__m64 a, __m64 b)
(V)PSHUFB: __m128i _mm_shuffle_epi8 (__m128i a, __m128i b)
VPSHUFB:__m256i _mm256_shuffle_epi8(__m256i a, __m256i b)
```
### SIMD Floating-Point Exceptions

None.

### Other Exceptions

Non-EVEX-encoded instruction, see Table 2-21, “Type 4 Class Exception Conditions.”

 --- 
<p align="right"><i>Source: Intel® 64 and IA-32 Architectures Software Developer's Manual, Combined Volumes (Order Number 325462-091US, March 2026)<br>Generated: 7-6-2026</i></p>
