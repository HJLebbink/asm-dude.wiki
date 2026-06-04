<b>VSM4RNDS4</b> — Performs Four Rounds of SM4 Encryption
<table>
	<tr>
		<td><b>Opcode/ Instruction</b></td>
		<td><b>Op/ En</b></td>
		<td><b>64/32 bit Mode Support</b></td>
		<td><b>CPUID Feature Flag</b></td>
		<td><b>Description</b></td>
	</tr>
	<tr>
		<td>VEX.128.F2.0F38.W0 DA /r VSM4RNDS4 xmm1, xmm2, xmm3/m128</td>
		<td>AV/V</td>
		<td></td>
		<td>AVX SM4</td>
		<td>Performs four rounds of SM4 encryption.</td>
	</tr>
	<tr>
		<td>VEX.256.F2.0F38.W0 DA /r VSM4RNDS4 ymm1, ymm2, ymm3/m256</td>
		<td>AV/V</td>
		<td></td>
		<td>AVX SM4</td>
		<td>Performs four rounds of SM4 encryption.</td>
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
		<td>ModRM:reg (w)</td>
		<td>VEX.vvvv (r)</td>
		<td>ModRM:r/m (r)</td>
		<td>N/A</td>
	</tr>
</table>


### Description

The SM4RNDS4 instruction performs four rounds of SM4 encryption. The instruction operates on independent 128-bit lanes.
Additional details can be found at: https://tools.ietf.org/html/draft-ribose-cfrg-sm4-10.

See “VSM4KEY4—Perform Four Rounds of SM4 Key Expansion” for the sbox table.

### Operation

```java
// see the VSM4KEY4 instruction for the definition of ROL32, lower_t
define L_RND(dword):
    tmp ← dword
    tmp ← tmp ^ ROL32(dword, 2)
    tmp ← tmp ^ ROL32(dword, 10)
    tmp ← tmp ^ ROL32(dword, 18)
    tmp ← tmp ^ ROL32(dword, 24)
    return tmp
define T_RND(dword):
    return L_RND(lower_t(dword))
define F_RND(X0, X1, X2, X3, round_key):
    return X0 ^ T_RND(X1 ^ X2 ^ X3 ^ round_key)
```

#### VSM4RNDS4 DEST, SRC1, SRC2

```java
VL = (128, 256) // VEX versions
KL ← VL/128
for i in 0..KL-1:
    P[0] ← SRC1.xmm[i].dword[0]
    P[1] ← SRC1.xmm[i].dword[1]
    P[2] ← SRC1.xmm[i].dword[2]
    P[3] ← SRC1.xmm[i].dword[3]
    C[0] ← F_RND(P[0], P[1], P[2], P[3], SRC2.xmm[i].dword[0])
    C[1] ← F_RND(P[1], P[2], P[3], C[0], SRC2.xmm[i].dword[1])
    C[2] ← F_RND(P[2], P[3], C[0], C[1], SRC2.xmm[i].dword[2])
    C[3] ← F_RND(P[3], C[0], C[1], C[2], SRC2.xmm[i].dword[3])
    DEST.xmm[i].dword[0] ← C[0]
    DEST.xmm[i].dword[1] ← C[1]
    DEST.xmm[i].dword[2] ← C[2]
    DEST.xmm[i].dword[3] ← C[3]
```
### Flags Affected

None.

### Intel C/C++ Compiler Intrinsic Equivalent
```c
VSM4RNDS4 __m128i _mm_sm4rnds4_epi32 (__m128i __A, __m128i __B);
VSM4RNDS4 __m256i _mm256_sm4rnds4_epi32 (__m256i __A, __m256i __B);
```
### SIMD Floating-Point Exceptions

None.

### Other Exceptions

See Table 2-23, “Type 6 Class Exception Conditions.”

 --- 
<p align="right"><i>Source: Intel® 64 and IA-32 Architectures Software Developer's Manual, Combined Volumes (Order Number 325462-091US, March 2026)<br>Generated: 7-6-2026</i></p>
