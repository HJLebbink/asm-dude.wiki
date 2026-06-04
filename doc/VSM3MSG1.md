<b>VSM3MSG1</b> — Perform Initial Calculation for the Next Four SM3 Message Words
<table>
	<tr>
		<td><b>Opcode/ Instruction</b></td>
		<td><b>Op/ En</b></td>
		<td><b>64/32 bit Mode Support</b></td>
		<td><b>CPUID Feature Flag</b></td>
		<td><b>Description</b></td>
	</tr>
	<tr>
		<td>VEX.128.NP.0F38.W0 DA /r VSM3MSG1 xmm1, xmm2, xmm3/m128</td>
		<td>AV/V</td>
		<td></td>
		<td>AVX SM3</td>
		<td>Performs an initial calculation for the next four SM3 message words using previous message words from xmm2 and xmm3/m128, storing the result in xmm1.</td>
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

The VSM3MSG1 instruction is one of the two SM3 message scheduling instructions. The instruction performs an
initial calculation for the next four SM3 message words.

### Operation

```java
define ROL32(dword, n):
    count ← n % 32
    dest ← (dword << count) | (dword >> (32-count))
    return dest
define P1(x):
    return x ^ ROL32(x, 15) ^ ROL32(x, 23)
```
#### VSM3MSG1 SRCDEST, SRC1, SRC2

```java
W[0] ← SRC2.dword[0]
W[1] ← SRC2.dword[1]
W[2] ← SRC2.dword[2]
W[3] ← SRC2.dword[3]
W[7] ← SRCDEST.dword[0]
W[8] ← SRCDEST.dword[1]
W[9] ← SRCDEST.dword[2]
W[10] ← SRCDEST.dword[3]
W[13] ← SRC1.dword[0]
W[14] ← SRC1.dword[1]
W[15] ← SRC1.dword[2]
TMP0 ← W[7] ^ W[0] ^ ROL32(W[13], 15)
TMP1 ← W[8] ^ W[1] ^ ROL32(W[14], 15)
TMP2 ← W[9] ^ W[2] ^ ROL32(W[15], 15)
TMP3 ← W[10] ^ W[3]
SRCDEST.dword[0] ← P1(TMP0)
SRCDEST.dword[1] ← P1(TMP1)
SRCDEST.dword[2] ← P1(TMP2)
SRCDEST.dword[3] ← P1(TMP3)
```

### Flags Affected

None.

### Intel C/C++ Compiler Intrinsic Equivalent
```c
VSM3MSG1 __m128i _mm_sm3msg1_epi32 (__m128i __A, __m128i __B, __m128i __C);
```
### SIMD Floating-Point Exceptions

None.

### Other Exceptions

See Table 2-21, “Type 4 Class Exception Conditions.”

 --- 
<p align="right"><i>Source: Intel® 64 and IA-32 Architectures Software Developer's Manual, Combined Volumes (Order Number 325462-091US, March 2026)<br>Generated: 7-6-2026</i></p>
