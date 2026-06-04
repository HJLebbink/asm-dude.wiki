<b>VMOVSH</b> — Move Scalar FP16 Value
<table>
	<tr>
		<td><b>Opcode/ Instruction</b></td>
		<td><b>Op/ En</b></td>
		<td><b>64/32 bit Mode Support</b></td>
		<td><b>CPUID Feature Flag</b></td>
		<td><b>Description</b></td>
	</tr>
	<tr>
		<td>EVEX.LLIG.F3.MAP5.W0 10 /r VMOVSH xmm1{k1}{z}, m16</td>
		<td>A</td>
		<td>V/V</td>
		<td>AVX512_FP16 OR AVX10.1</td>
		<td>Move FP16 value from m16 to xmm1 subject to writemask k1.</td>
	</tr>
	<tr>
		<td>EVEX.LLIG.F3.MAP5.W0 11 /r VMOVSH m16{k1}, xmm1</td>
		<td>B</td>
		<td>V/V</td>
		<td>AVX512_FP16 OR AVX10.1</td>
		<td>Move low FP16 value from xmm1 to m16 subject to writemask k1.</td>
	</tr>
	<tr>
		<td>EVEX.LLIG.F3.MAP5.W0 10 /r VMOVSH xmm1{k1}{z}, xmm2, xmm3</td>
		<td>C</td>
		<td>V/V</td>
		<td>AVX512_FP16 OR AVX10.1</td>
		<td>Move low FP16 values from xmm3 to xmm1 subject to writemask k1. Bits 127:16 of xmm2 are copied to xmm1[127:16].</td>
	</tr>
	<tr>
		<td>EVEX.LLIG.F3.MAP5.W0 11 /r VMOVSH xmm1{k1}{z}, xmm2, xmm3</td>
		<td>D</td>
		<td>V/V</td>
		<td>AVX512_FP16 OR AVX10.1</td>
		<td>Move low FP16 values from xmm3 to xmm1 subject to writemask k1. Bits 127:16 of xmm2 are copied to xmm1[127:16].</td>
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
		<td>Scalar</td>
		<td>ModRM:reg (w)</td>
		<td>ModRM:r/m (r)</td>
		<td>N/A</td>
		<td>N/A</td>
	</tr>
	<tr>
		<td>B</td>
		<td>Scalar</td>
		<td>ModRM:r/m (w)</td>
		<td>ModRM:reg (r)</td>
		<td>N/A</td>
		<td>N/A</td>
	</tr>
	<tr>
		<td>C</td>
		<td>N/A</td>
		<td>ModRM:reg (w)</td>
		<td>VEX.vvvv (r)</td>
		<td>ModRM:r/m (r)</td>
		<td>N/A</td>
	</tr>
	<tr>
		<td>D</td>
		<td>N/A</td>
		<td>ModRM:r/m (w)</td>
		<td>VEX.vvvv (r)</td>
		<td>ModRM:reg (r)</td>
		<td>N/A</td>
	</tr>
</table>


### Description

This instruction moves a FP16 value to a register or memory location.

The two register-only forms are aliases and differ only in where their operands are encoded; this is a side effect of
the encodings selected.

### Operation


#### VMOVSH dest, src (two operand load)

```java
IF k1[0] or no writemask:
    DEST.fp16[0] ← SRC.fp16[0]
ELSE IF *zeroing*:
    DEST.fp16[0] ← 0
// ELSE DEST.fp16[0] remains unchanged
DEST[MAXVL:16] ← 0
```
#### VMOVSH dest, src (two operand store)

```java
IF k1[0] or no writemask:
    DEST.fp16[0] ← SRC.fp16[0]
// ELSE DEST.fp16[0] remains unchanged
```

#### VMOVSH dest, src1, src2 (three operand copy)

```java
IF k1[0] or no writemask:
    DEST.fp16[0] ← SRC2.fp16[0]
ELSE IF *zeroing*:
    DEST.fp16[0] ← 0
// ELSE DEST.fp16[0] remains unchanged
DEST[127:16] ← SRC1[127:16]
DEST[MAXVL:128] ← 0
```
### Intel C/C++ Compiler Intrinsic Equivalent
```c
VMOVSH __m128h _mm_load_sh (void const* mem_addr);
VMOVSH __m128h _mm_mask_load_sh (__m128h src, __mmask8 k, void const* mem_addr);
VMOVSH __m128h _mm_maskz_load_sh (__mmask8 k, void const* mem_addr);
VMOVSH __m128h _mm_mask_move_sh (__m128h src, __mmask8 k, __m128h a, __m128h b);
VMOVSH __m128h _mm_maskz_move_sh (__mmask8 k, __m128h a, __m128h b);
VMOVSH __m128h _mm_move_sh (__m128h a, __m128h b);
VMOVSH void _mm_mask_store_sh (void * mem_addr, __mmask8 k, __m128h a);
VMOVSH void _mm_store_sh (void * mem_addr, __m128h a);
```
### SIMD Floating-Point Exceptions

None

### Other Exceptions

 --- 
<p align="right"><i>Source: Intel® 64 and IA-32 Architectures Software Developer's Manual, Combined Volumes (Order Number 325462-091US, March 2026)<br>Generated: 7-6-2026</i></p>
