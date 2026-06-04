<b>VSHA512MSG2</b> — Perform a Final Calculation for the Next Four SHA512 Message Qwords
<table>
	<tr>
		<td><b>Opcode/ Instruction</b></td>
		<td><b>Op/ En</b></td>
		<td><b>64/32 bit Mode Support</b></td>
		<td><b>CPUID Feature Flag</b></td>
		<td><b>Description</b></td>
	</tr>
	<tr>
		<td>VEX.256.F2.0F38.W0 CD 11:rrr:bbb VSHA512MSG2 ymm1, ymm2</td>
		<td>AV/V</td>
		<td></td>
		<td>AVX SHA512</td>
		<td>Performs the final calculation for the next four SHA512 message qwords using previous message qwords from ymm1 and ymm2, storing the result in ymm1.</td>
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
		<td>ModRM:r/m (r)</td>
		<td>N/A</td>
		<td>N/A</td>
	</tr>
</table>


### Description

The VSHA512MSG2 instruction is one of the two SHA512 message scheduling instructions. The instruction
performs the final calculation for the next four SHA512 message qwords.
See https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.180-4.pdf for more information on the SHA512 standard.

### Operation

```java
define ROR64(qword, n):
    count ← n % 64
    dest ← (qword >> count) | (qword << (64-count))
    return dest
define SHR64(qword, n):
    return qword >> n
define s1(qword):
    return ROR64(qword,19) ^ ROR64(qword, 61) ^ SHR64(qword, 6)
```
#### VSHA512MSG2 SRCDEST, SRC1

```java
W[14] ← SRC1.qword[2]
W[15] ← SRC1.qword[3]
W[16] ← SRCDEST.qword[0] + s1(W[14])
W[17] ← SRCDEST.qword[1] + s1(W[15])
W[18] ← SRCDEST.qword[2] + s1(W[16])
W[19] ← SRCDEST.qword[3] + s1(W[17])
SRCDEST.qword[3] ← W[19]
SRCDEST.qword[2] ← W[18]
SRCDEST.qword[1] ← W[17]
SRCDEST.qword[0] ← W[16]
```
### Flags Affected

None.

### Intel C/C++ Compiler Intrinsic Equivalent
```c
VSHA512MSG2 __m256i _mm256_sha512msg2_epi64 (__m256i __A, __m256i __B);
```
### SIMD Floating-Point Exceptions

None.

### Other Exceptions

See Table 2-23, “Type 6 Class Exception Conditions.”

 --- 
<p align="right"><i>Source: Intel® 64 and IA-32 Architectures Software Developer's Manual, Combined Volumes (Order Number 325462-091US, March 2026)<br>Generated: 7-6-2026</i></p>
