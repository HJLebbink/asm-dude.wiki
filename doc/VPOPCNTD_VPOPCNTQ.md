<b>VPOPCNTD / VPOPCNTQ</b> —  Return the Count of Number of Bits Set to 1 in DWORD/QWORD
<table>
	<tr>
		<td><b>Opcode/ Instruction</b></td>
		<td><b>Op/ En</b></td>
		<td><b>64/32 bit Mode Support</b></td>
		<td><b>CPUID Feature Flag</b></td>
		<td><b>Description</b></td>
	</tr>
	<tr>
		<td>EVEX.512.66.0F38.W0 55 /r VPOPCNTD zmm1{k1}{z}, zmm2/m512/m32bcst</td>
		<td>A</td>
		<td>V/V</td>
		<td>AVX512_VPOPCN TDQ</td>
		<td>Counts the number of bits set to one in zmm2/m512/m32bcst and puts the result in zmm1 with writemask k1.</td>
	</tr>
	<tr>
		<td>EVEX.512.66.0F38.W1 55 /r VPOPCNTQ zmm1{k1}{z}, zmm2/m512/m64bcst</td>
		<td>A</td>
		<td>V/V</td>
		<td>AVX512_VPOPCN TDQ</td>
		<td>Counts the number of bits set to one in zmm2/m512/m64bcst and puts the result in zmm1 with writemask k1.</td>
	</tr>
</table>


### Instruction Operand Encoding
<table>
	<tr>
		<td><b>Op/En Tuple Operand 1 Operand 2 Operand 3 Operand 4</b></td>
	</tr>
	<tr>
		<td>A FULL ModRM:reg (w) ModRM:r/m (r) NA NA</td>
	</tr>
</table>


### Description
This instruction counts the number of bits set to one in each dword or qword element of its source (e.g., zmm2 or
memory) and places the results in the destination register (zmm1). The EVEX encoded form of this instruction
supports memory fault suppression.

### Operation


#### VPOPCNTD
```java
(KL, VL) = (4, 128), (8, 256), (16, 512)
FOR j ← 0 TO KL-1
    IF MaskBit(j) OR *no writemask*
        DEST.dword[j] ← POPCNT(SRC.dword[j])
    ELSE IF *merging-masking*
        *DEST.dword[j] remains unchanged*
    ELSE 
        DEST.dword[j] ← 0
DEST[MAX_VL-1:VL] ← 0
```
#### VPOPCNTQ
```java
(KL, VL) = (2, 128), (4, 256), (8, 512)
FOR j ← 0 TO KL-1
    IF MaskBit(j) OR *no writemask*
        DEST.qword[j] ← POPCNT(SRC.qword[j])
    ELSE IF *merging-masking*
        *DEST.qword[j] remains unchanged*
    ELSE 
        DEST.qword[j] ← 0
DEST[MAX_VL-1:VL] ← 0
```
### Intel C/C++ Compiler Intrinsic Equivalent
```c
VPOPCNTD __m512i  _mm512_popcnt_epi32(__m512i);
VPOPCNTD __m512i  _mm512_mask_popcnt_epi32(__m512i, __mmask16, __m512i);
VPOPCNTD __m512i  _mm512_maskz_popcnt_epi32(__mmask16, __m512i);
VPOPCNTQ __m512i  _mm512_popcnt_epi64(__m512i);
VPOPCNTQ __m512i  _mm512_mask_popcnt_epi64(__m512i, __mmask8, __m512i);
VPOPCNTQ __m512i  _mm512_maskz_popcnt_epi64(__mmask8, __m512i);
5-34
Ref. # 319433-029
```
### SIMD Floating-Point Exceptions
None.

### Other Exceptions

See Type E4

 --- 
<p align="right"><i>Source: Intel® Architecture Instruction Set Extensions Programming Reference (APRIL 2017)<br>Generated: 08/16/17 17:02:15</i></p>
