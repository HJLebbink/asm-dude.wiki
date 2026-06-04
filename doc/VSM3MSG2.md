<b>VSM3MSG2</b> — Perform Final Calculation for the Next Four SM3 Message Words
<table>
	<tr>
		<td><b>Opcode/ Instruction</b></td>
		<td><b>Op/ En</b></td>
		<td><b>64/32 bit Mode Support</b></td>
		<td><b>CPUID Feature Flag</b></td>
		<td><b>Description</b></td>
	</tr>
	<tr>
		<td>VEX.128.66.0F38.W0 DA /r VSM3MSG2 xmm1, xmm2, xmm3/m128</td>
		<td>AV/V</td>
		<td></td>
		<td>AVX SM3</td>
		<td>Performs the final calculation for the next four SM3 message words using previous message words from xmm2 and xmm3/m128, storing the result in xmm1.</td>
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
		<td>ModRM:reg (r, w)</td>
		<td>VEX.vvvv (r)</td>
		<td>ModRM:r/m (r)</td>
		<td>N/A</td>
	</tr>
</table>


### Description

The VSM3MSG2 instruction is one of the two SM3 message scheduling instructions. The instruction performs the
final calculation for the next four SM3 message words.

### Operation

```java
//see the VSM3MSG1 instruction for definition of ROL32()
```
#### VSM3MSG2 SRCDEST, SRC1, SRC2

```java
WTMP[0] ← SRCDEST.dword[0]
WTMP[1] ← SRCDEST.dword[1]
WTMP[2] ← SRCDEST.dword[2]
WTMP[3] ← SRCDEST.dword[3]
// Dword array W[] has indices are based on the SM3 specification.
W[3] ← SRC1.dword[0]
W[4] ← SRC1.dword[1]
W[5] ← SRC1.dword[2]
W[6] ← SRC1.dword[3]
W[10] ← SRC2.dword[0]
W[11] ← SRC2.dword[1]
W[12] ← SRC2.dword[2]
W[13] ← SRC2.dword[3]
W[16] ← ROL32(W[3], 7) ^ W[10] ^ WTMP[0]
W[17] ← ROL32(W[4], 7) ^ W[11] ^ WTMP[1]
W[18] ← ROL32(W[5], 7) ^ W[12] ^ WTMP[2]
W[19] ← ROL32(W[6], 7) ^ W[13] ^ WTMP[3]
W[19] ← W[19] ^ ROL32(W[16], 6) ^ ROL32(W[16], 15) ^ ROL32(W[16], 30)
SRCDEST.dword[0] ← W[16]
SRCDEST.dword[1] ← W[17]
SRCDEST.dword[2] ← W[18]
SRCDEST.dword[3] ← W[19]
```
### Flags Affected

None.

### Intel C/C++ Compiler Intrinsic Equivalent
```c
VSM3MSG2 __m128i _mm_sm3msg2_epi32 (__m128i __A, __m128i __B, __m128i __C);
```
### SIMD Floating-Point Exceptions

None.

### Other Exceptions

See Table 2-21, “Type 4 Class Exception Conditions.”

 --- 
<p align="right"><i>Source: Intel® 64 and IA-32 Architectures Software Developer's Manual, Combined Volumes (Order Number 325462-091US, March 2026)<br>Generated: 7-6-2026</i></p>
